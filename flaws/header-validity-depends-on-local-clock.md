# Consensus header validity depends on local wall-clock time

Severity: Medium

## Summary

`index_header` rejects a header as permanently invalid if its timestamp is more than `MAX_FUTURE_DRIFT_SECS` ahead of the validating node's *local* system clock. Because this check is part of header admission (consensus validity), nodes with different clock skews can permanently disagree about whether a header is valid. Those timestamps also feed LWMA difficulty.

## Impact

- Temporary consensus partitions based purely on local clock skew: a header timestamped near `now + drift` is accepted by nodes whose clocks are equal or ahead, and rejected by nodes whose clocks are behind.
- Once a future-skewed header is accepted, it influences the LWMA retarget on accepting nodes, so clock skew indirectly affects difficulty.
- A miner can deliberately publish blocks timestamped near the future bound to maximize the set of nodes that disagree.

## Evidence

Future-time check against local wall clock during header admission:

- `src/chain/index.rs:135-145` rejects `hdr.time > now_secs() + MAX_FUTURE_DRIFT_SECS`.
- `src/chain/time.rs:20-26` `now_secs` reads the local system clock.
- `src/params/mod.rs:57` `MAX_FUTURE_DRIFT_SECS = 2 * 60 * 60`.

These timestamps feed LWMA:

- `src/chain/pow.rs:270-276` computes per-step solve times from header timestamps.
- `src/chain/pow.rs:282-290` averages solve time and scales the next target.

Note the rejection is treated as a hard validity error (`bail!`), not as relay/mempool policy, so it permanently affects whether the header is indexed on that node.

## Attack scenario

1. A miner produces a block with `time` close to `now + MAX_FUTURE_DRIFT_SECS` relative to a typical clock.
2. Nodes with correct or fast clocks index it; nodes with slow clocks reject it as too-far-in-future.
3. The network temporarily splits on this header. The split heals only as wall-clock advances, but during the window, fork-choice and mining diverge.
4. On accepting nodes, the future timestamp also perturbs LWMA difficulty.

## Notes / nuance

A future-drift bound is standard (Bitcoin uses ~2h too), and some wall-clock dependence is unavoidable for an upper time bound. The concern here is that it is applied as permanent header validity rather than as a re-evaluated admission policy, and that the accepted timestamp then feeds difficulty. Bitcoin mitigates with the median-time-past lower bound (present here) plus a re-checkable future bound and a network-adjusted time source.

## Recommended remediation

- Treat the future-time check as a re-evaluatable admission/relay policy: defer headers that are too far in the future and retry later, rather than permanently rejecting/indexing inconsistently.
- Consider a network-adjusted time source (bounded median of peer times) instead of raw local clock, with a hard cap.
- Document explicitly that the lower bound (MTP) is the consensus-objective bound and the upper bound is a bounded policy.
