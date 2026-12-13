---
title: "Hardening discv4 discovery: per-subnet routing-table limits in Nethermind"
description: "Eclipse-resistance for Ethereum's discv4 via per-subnet routing-table caps, matched-pong verdict pairing, and measured fixes — Nethermind PR #16416."
---

This is the story of a pull request. [Nethermind PR #16416](https://github.com/NethermindEth/nethermind/pull/16416), to be precise: *"feat(discovery)!: limit discv4 routing-table entries per subnet."* Ten rounds of review, a dozen distinct findings, and a lot of nanoseconds measured. Here's what it does, why the naive version was wrong in several interesting ways, and what the reviewers caught.

If you run an Ethereum node, its discv4 routing table is your client's phone book for the network. Kademlia buckets hold the peers you know about; bonding (ping/pong) decides who gets a slot. And historically, there was nothing stopping one IP subnet from filling the whole book. Fill the book and you choose who your node talks to — that's the beginning of an eclipse attack.

## What the limiter does

The change caps how many active routing-table entries a single IP subnet may hold, following geth v1.16.5's `table.go`: a **table limit of 10** entries per subnet across the whole table, and a **bucket limit of 2** per subnet within a single Kademlia bucket. The subnet key is IPv4 /24 or IPv6 /64 for public addresses; LAN addresses (loopback, private, CGNAT, link-local, IPv6 ULA) bypass the limiter, matching geth's `AddrIsLAN` behavior.

The core lives in one struct, [`IpSubnetKey`](https://github.com/NethermindEth/nethermind/blob/master/src/Nethermind/Nethermind.Network.Core/IpSubnetKey.cs) — an allocation-free, explicit-layout 18-byte key for an IP address or masked subnet prefix — and one gate, [`DiscoveryNodeLimiter`](https://github.com/NethermindEth/nethermind/blob/master/src/Nethermind/Nethermind.Network.Discovery/Kademlia/DiscoveryNodeLimiter.cs), which wraps admission with per-subnet charge accounting:

```csharp
// DiscoveryNodeLimiter.TryAdmitLocked, simplified
if (IsExempt(node))            // self, bootnodes, static, trusted — keep their slots
{
    ReleaseLocked(node);
    return true;
}
if (GetKey(node) is not { } key)   // moved to LAN: drop the old charge, admit
{
    ReleaseLocked(node);
    return true;
}
if (CountInBucket(bucketNodes, key, node.Id) >= BucketLimit) return false;
if (_counts[key] >= TableLimit) return false;

_counts[key] = tableCount + 1;     // charge the slot
if (_held.TryGetValue(node.Id, out previousKey)) Decrement(previousKey);  // moved subnets: release the old one
_held[node.Id] = key;
return true;
```

Simple enough on the surface. The interesting parts are the five places where the straightforward version was wrong.

## 1. Identity exemptions must not consume slots

The first design question was ordering: exemptions (self, bootnodes, static and trusted peers) are evaluated *before* any count is touched. An exempt node never consumes a subnet slot, and if it previously held a charge, the charge is released.

This sounds obvious, but it interacts with everything below. A bootnode that gets re-admitted through the normal path must end up charged *zero* slots; a revoked exemption that was never charged (because it was always exempt) must start being charged the moment the exemption goes away. Getting this wrong in either direction either leaks slots or lets an attacker park entries that don't count.

## 2. A rejected refresh must leave the incumbent charged

Consider a bucket that already holds node X on subnet S, where S is at its table limit. A refresh arrives for X — new endpoint, same identity. The limiter rejects the refresh. Now X is *active in the table but holds no charge*, because the only code path that charges runs when admission succeeds.

If you don't fix that, the subnet silently shows one free slot it doesn't have, and the next admission for a different node on S slips past the table limit. The fix is `ChargeRetainedIncumbent`: on rejection, if the incumbent is already in the bucket without a charge, charge it, so later admissions elsewhere see the full subnet.

## 3. Verdicts must ride the bond, not the peer record

This was the subtle one, and it took a review round to get right.

The original design recorded the admission verdict on a per-*peer* structure keyed by node hash: "this peer's bonding verdict is Full/Rejected/Added..." The problem: **bonding is per-ping, not per-peer**. Two bonds to the same peer can overlap in time — the Kademlia module can bond a node while a refresh task is also bonding it. If the verdict is stored per-peer, the second bond's completion overwrites the first bond's verdict, and the consumer of the first bond reads a verdict that describes *someone else's* ping.

The fix stores the verdict on the *response* of the bond whose ping produced it. `DiscoveryResponse<T>` carries a nullable `AdmissionVerdict`, written by the per-call `PongMsgHandler` at the moment the matching pong completes the bond:

```csharp
// PongMsgHandler — completes only the bond whose ping this pong echoes
public bool Complete(DiscoveryMsg msg, BucketAddResult? admissionVerdict) =>
    Matches(msg)
    && TaskCompletionSource.TrySetResult(DiscoveryResponse<PongMsg>.From((PongMsg)msg, admissionVerdict));
```

A pong from any other endpoint matches nothing, so it can neither bond that endpoint nor preempt the genuine reply. The consumer (`TryBond` → `KademliaAdapter`) reads the verdict off its own response object. No shared mutable verdict state, no cross-bond contamination. The old per-peer field was deleted.

There is a deliberate fail-closed edge here: the generic `Handle` dispatch path carries no verdict, so a bond completed that way fails the publish gate closed. Bonds the code cares about go through `Complete` with a recorded verdict.

## 4. Refresh tasks must own their markers

`NodeHealthTracker` runs refresh tasks under a `_stateGate` lock, and each refresh registration carries an incrementing ownership token. The rule: **a refresh task may only record success, failure, or marker-disarm while it still owns the marker**.

Why this matters: the common sequence is pong → record liveness immediately at receipt → then, when the awaiting task wakes, record the refresh outcome. If the task that wakes is *not* the task that owns the current registration (it was superseded by a newer refresh), its success recording would disarm the newer task's marker — the newer refresh would think it completed and stop watching a node that may be dead.

So `OnRefreshPingSucceeded` / `OnRefreshPingFailed` compare the waking task's token against the registration before touching anything:

```csharp
// NodeHealthTracker
private void OnRefreshPingSucceeded(TNode node, long token)
{
    TKadKey nodeHash = nodeHashProvider.GetHash(node);
    lock (_stateGate)
    {
        if (_isRefreshing.TryGetValue(nodeHash, out long current) && current == token)
        {
            OnIncomingMessageFromUnderGate(node);
        }
    }
}
```

Liveness is recorded exactly once per pong, at receipt, under the gate. A superseded task replays nothing.

## 5. A refresh of the same identity must not re-consume a slot

When a node refreshes *in place* — same identity, same subnet — that's neither an admission nor a move. The limiter short-circuits it before any count or re-check: if the held key equals the new key, return admitted without touching the counters. Without this, every successful refresh ping would consume a new slot and leak charges until the subnet appeared full.

The mirror case is a node that moves subnets: then the old charge is decremented and the new one taken, atomically under the limiter lock. And the lock order is fixed — routing-table lock, then limiter lock — because `TryAdmit`/`Release` run under the table lock while `WouldAdmit` runs on the peer-candidate consumer thread, and the limiter never calls back into the table.

## The measurement discipline

Almost every performance decision in this PR was settled by measurement, not argument. The pattern, every time: same-process A/B in adjacent time pairs (the machine has amd_pstate drift, up to ~37% same-code swing, so adjacent pairs are mandatory, with duplicate-instance A/A′ controls to establish the noise floor).

Two examples:

- **Gating replacement-cache cleanup to `Added`-only.** Removing a stale parked copy from the replacement cache on every add *and* refresh costs a dictionary probe; restricting it to `Added` (the only path that can leave a stale parked copy, since `Full` is the only `DoubleEndedLru` outcome for an absent key) measured 24.28 → 14.91 ns/op, ~38% faster on the probe path. Landed.
- **Reusing the `_held` lookup for the previous-key decrement.** Keeping the 24-byte `IpSubnetKey` live across the `CountInBucket` call cost more than the hot-cache dictionary probe it saved: ~3–4% *slower*, consistently, with control runs agreeing. Declined, with the numbers posted for the reviewer.

The reviewers also pushed back on what to measure: an "optimization" that can't show a delta on a realistic path doesn't land. Fair rule.

## Where it stands

As of this writing the PR is still open and in review — ten rounds in, with per-bond pairing, stale-replacement, and persistence-selector findings from Lukasz, svlachakis, marcin, flcl42 and others all addressed code-side. The verdict enum at the heart of it is four words long:

```csharp
public enum BucketAddResult
{
    Added,
    Refreshed,
    Full,
    Rejected
}
```

Four words, and ten rounds to pin down exactly who gets to say them, when, and to whom. That's discovery code for you.

*Code references: [`IpSubnetKey`](https://github.com/NethermindEth/nethermind/blob/master/src/Nethermind/Nethermind.Network.Core/IpSubnetKey.cs), [`DiscoveryNodeLimiter`](https://github.com/NethermindEth/nethermind/blob/master/src/Nethermind/Nethermind.Network.Discovery/Kademlia/DiscoveryNodeLimiter.cs), [`KBucket`](https://github.com/NethermindEth/nethermind/blob/master/src/Nethermind/Nethermind.Kademlia/KBucket.cs), [`NodeHealthTracker`](https://github.com/NethermindEth/nethermind/blob/master/src/Nethermind/Nethermind.Kademlia/NodeHealthTracker.cs), [`PongMsgHandler`](https://github.com/NethermindEth/nethermind/blob/master/src/Nethermind/Nethermind.Network.Discovery/Discv4/Kademlia/Handlers/PongMsgHandler.cs), [PR #16416](https://github.com/NethermindEth/nethermind/pull/16416).*
