# Recovery fork-choice ignores bad-block markers

Severity: High

## Summary

Normal reorg selection refuses tips marked bad, but journal-less recovery and best-tip reconstruction do not consistently filter the bad-block set. A valid-PoW invalid-body block can be marked bad during normal operation, then selected again after restart/recovery because it still has indexed high chainwork and stored block bytes.

## Impact

A remote peer/miner that can deliver a higher-work invalid-body block can trigger a persistent restart/recovery denial of service. The node may repeatedly select the same known-bad high-work candidate during recovery and fail while rebuilding state, requiring manual database surgery.

## Evidence

The normal reorg path checks the bad-block marker at entry:

- `src/chain/reorg.rs:1070-1073` returns early if `new_tip` is marked bad.

When applying a candidate branch fails for reasons other than missing block bytes, the block and new tip are marked bad:

- `src/chain/reorg.rs:1273-1283` calls `mark_bad` for the failing block and candidate tip.
- `src/chain/reorg.rs:399-407` stores bad markers in `db.meta` under `k_bad`.

Recovery candidate selection ignores those bad markers:

- `src/chain/reorg.rs:290-311` `best_tip_with_block_bytes` scans `db.blocks` and chooses the highest-work indexed block without checking `is_bad`.
- `src/chain/reorg.rs:319-340` `best_header_tip` chooses the highest-work header without checking `is_bad`.
- `src/chain/reorg.rs:709-746` `pick_best_rebuildable_tip` accepts those candidates without filtering bad tips.
- `src/chain/reorg.rs:634-654` `can_rebuild_to_tip` only checks block-byte presence, not whether the path contains a bad block.

Recovery then tries to apply the selected chain:

- `src/chain/reorg.rs:657-678` `rebuild_state_to_tip` clears state and validates/applies each block. A known-bad high-work candidate can fail here again.

## Attack scenario

1. The attacker mines or obtains a valid-PoW header with more chainwork than the victim's current tip, but the block body is invalid.
2. The victim receives and stores/indexes the block/header.
3. `maybe_reorg_to` attempts to apply the branch, fails body validation, and marks the block/tip bad.
4. The node later restarts or enters journal-less recovery.
5. Recovery scans stored block bytes and indexed headers, finds the bad candidate has the most work, and chooses it again because bad markers are ignored.
6. Rebuild fails again, potentially preventing normal startup/recovery.

## Recommended remediation

- Make every fork-choice/recovery candidate selector filter `is_bad` tips and bad ancestors.
- Make `can_rebuild_to_tip` walk the candidate path and reject any block marked bad.
- When marking a block bad, consider marking descendants bad or maintaining a bad-ancestor index.
- Add regression tests for: receive invalid high-work block, mark bad, restart/recover, ensure recovery selects the best non-bad rebuildable tip.
