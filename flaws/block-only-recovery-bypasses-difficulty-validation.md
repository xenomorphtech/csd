# Block-only recovery bypasses difficulty, timestamp, and genesis validation

Severity: High

## Summary

The block-only recovery path (`best_tip_from_blocks_only`) selects a canonical tip using only a minimal header check: header hash matches the storage key, bits are within the PoW limit, and the hash satisfies PoW under the block's own self-declared bits. It does not enforce the LWMA expected difficulty (`expected_bits`), the timestamp rules (min spacing, MTP, future drift), or the genesis identity check. The selected chain's bodies are then applied without re-running header PoW/difficulty/time validation.

## Impact

In recovery/fallback mode, a node can select and apply a chain that has valid PoW against arbitrary self-declared bits but violates the real consensus difficulty schedule, timestamp rules, or genesis identity. Because the difficulty rule is what makes PoW expensive, an attacker who can get block bytes into `db.blocks` (see the "invalid blocks stored before validation" finding) can craft a low-difficulty but high-`chainwork`-claiming or otherwise non-canonical chain that recovery accepts.

## Evidence

The minimal header check used by block-only recovery:

- `src/chain/reorg.rs:154-165` `header_min_valid` checks only:
  - `header_hash_matches_key`
  - `bits_within_pow_limit`
  - `pow_ok` against the block's own bits

It does NOT call `expected_bits`, MTP/spacing/future checks, or compare against `GENESIS_HASH`.

The full consensus header rules that this path skips live in `index_header`:

- `src/chain/index.rs:96-105` genesis identity (`GENESIS_HASH`) enforcement.
- `src/chain/index.rs:118-145` time rules: min spacing, MTP, future drift.
- `src/chain/index.rs:150-158` `bits_within_pow_limit` plus exact match to `expected_bits`.
- `src/chain/index.rs:160-163` PoW.

Block-only tip selection and work accumulation rely on `header_min_valid` and per-block `work_from_bits`:

- `src/chain/reorg.rs:212-259` `best_tip_from_blocks_only` walks block-prev chains, applying only `header_min_valid` and `work_from_bits`.
- `src/chain/reorg.rs:265-287` accumulates height/chainwork and picks the best candidate.

The selected chain is then applied without header re-validation:

- `src/chain/reorg.rs:738-744` `pick_best_rebuildable_tip` accepts the blocks-only best.
- `src/chain/reorg.rs:657-678` `rebuild_state_to_tip` applies each block via `validate_and_apply_block`.
- `src/state/utxo.rs:167-206` validates body/merkle/coinbase, but not header PoW/difficulty/time/genesis.

## Attack scenario

1. The attacker gets block bytes into the victim's `db.blocks` (e.g., via the GetBlock storage path that persists before full validation, or by serving headers+blocks that index but later fail higher-level checks).
2. The header index becomes unavailable/corrupt or the node enters journal-less, blocks-only recovery.
3. `best_tip_from_blocks_only` selects a chain whose bits do not match the LWMA schedule, whose timestamps are invalid, or whose genesis differs, because only `header_min_valid` is applied.
4. `rebuild_state_to_tip` applies that chain's bodies, adopting a non-canonical chain.

## Recommended remediation

- In `header_min_valid` and the blocks-only walk, enforce the full header consensus rules: genesis identity, `expected_bits` (LWMA), and timestamp rules (min spacing, MTP, future-drift policy).
- Prefer reconstructing the header index and reusing `index_header` validation rather than a parallel, weaker checker.
- Never select a recovery tip whose ancestry has not passed identical validation to the normal admission path.
- Add tests that feed blocks with wrong `bits` / bad timestamps / foreign genesis into blocks-only recovery and assert they are rejected.
