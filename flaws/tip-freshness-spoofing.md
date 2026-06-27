# Miner tip-freshness can be spoofed by any Tip response

Severity: Medium

## Summary

The miner gate requires a "fresh tip" (`is_tip_fresh`) as one condition for mining. But `last_tip_seen_unix` is updated on *any* `SyncResponse::Tip`, before the advertised tip is validated or even known. An eclipsing peer can keep `tip_fresh = true` by replying to `GetTip` with a zero or unknown tip, while never advancing the victim's view of real network work.

## Impact

Combined with the header-only work gating issue, an attacker who eclipses a miner can keep the miner's freshness signal green while controlling whether `best_peer_work` ever exceeds local work. The attacker can keep a behind-the-network miner mining on a stale local chain (it sees a connected, "fresh" peer and no higher known work), wasting hashpower and inducing stale forks. Note also that `peer_stable` is computed in the gate but not actually used in the gating condition.

## Evidence

Freshness is marked before validating the advertised tip:

- `src/net/node.rs:3738` `mark_tip_seen(&last_tip_seen_unix)` runs unconditionally on a Tip response.
- `src/net/node.rs:3745-3749` a zero tip is inserted with zero work and still bumps score.
- `src/net/node.rs:3755-3761` an unknown advertised tip clears peer work/tip state, but the freshness mark already happened above.

Freshness helper and miner gate:

- `src/net/node.rs:1153-1157` `is_tip_fresh` only checks elapsed time since `last_tip_seen_unix`.
- `src/cli/main.rs:1368-1372` reads `tip_fresh`, `peer_stable`, `best_peer_height`, `best_peer_work`.
- `src/cli/main.rs:1393-1397` gates mining on `peers >= 1 && tip_fresh && best_peer_work <= local_work`.
- `src/cli/main.rs:1370` computes `peer_stable` but it is absent from the `if` at `src/cli/main.rs:1397`.

## Attack scenario

1. The attacker eclipses (or is the only/dominant peer of) a miner that is behind the honest chain.
2. The victim periodically issues `GetTip`. The attacker replies with `hash = 0` or an unknown low/no-work tip.
3. Each reply refreshes `last_tip_seen_unix`, so `tip_fresh` stays true; `best_peer_work` stays `0`/below local work.
4. The gate sees `peers >= 1`, `tip_fresh`, and `best_peer_work <= local_work`, and permits mining on the stale local chain.
5. The victim's hashpower is wasted on a chain the honest network has already moved past.

## Recommended remediation

- Only mark the tip "fresh" when a peer advertises a tip that is known/indexed and at least as good as the local tip (i.e., evidence of real network progress), not for arbitrary/zero/unknown tips.
- Incorporate `peer_stable` (or remove it) and require the freshness signal to come from peers with validated work.
- Consider requiring a minimum number of distinct peers and validated-work agreement before treating the local view as "synced enough to mine".
- Add anti-eclipse measures (diverse outbound peers, anchor connections) so a single peer cannot fully control freshness/work signals.
