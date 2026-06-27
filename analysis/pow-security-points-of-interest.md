# PoW protocol security points of interest

This document maps the consensus and implementation areas that matter most for security of the proof-of-work protocol. It is meant as an audit guide: each point lists what to review, why it matters, and the source locations that implement it.

## 1. Chain identity and genesis binding

Why it matters:

A PoW node must not accidentally accept a chain from another network. The genesis header is the root of all subsequent work, so the production path must bind header validation to the configured genesis hash and chain parameters.

Source references:

- `src/params/mod.rs:4-11` defines `CHAIN_ID` and `CHAIN_ID_HASH`.
- `src/params/mod.rs:75-80` defines the production `GENESIS_HASH`.
- `src/chain/index.rs:95-105` enforces that a genesis header (`prev == [0;32]`) matches `GENESIS_HASH` in non-test builds and has no parent.
- `src/chain/genesis.rs` builds and persists the genesis block/header for node initialization.

Security questions:

- Are all header-admission paths forced through `index_header`, or are there fallback paths that can accept a foreign genesis?
- Are test-only allowances impossible to enable in production builds?
- Does recovery rebuild enforce the same genesis identity as normal sync?

Related finding:

- `flaws/block-only-recovery-bypasses-difficulty-validation.md`

## 2. Canonical header serialization and hashing

Why it matters:

Every node must compute exactly the same header hash. Any accidental serde/bincode-dependent encoding in consensus hashing can create consensus splits.

Source references:

- `src/chain/index.rs:22-30` documents the fixed header-hash layout.
- `src/chain/index.rs:32-50` implements `header_hash` using explicit fields and little-endian numeric encodings.
- `src/types/mod.rs` defines `BlockHeader` and the block/transaction types consumed by the hash and validation paths.

Security questions:

- Is `header_hash` the only hash used for PoW, block IDs, storage keys, reorg paths, and network requests?
- Are any consensus-critical hashes still using generic serialization?
- Are version/time/bits/nonce widths fixed and stable across releases?

## 3. Compact target parsing and canonicality

Why it matters:

Compact target encodings are historically bug-prone. Invalid, negative/sign-bit, zero, overflow, non-canonical, or above-limit targets can weaken PoW if accepted inconsistently.

Source references:

- `src/chain/pow.rs:13-23` documents and parses Bitcoin-style compact bits.
- `src/chain/pow.rs:25-56` implements `bits_to_target_bytes`; invalid encodings return zero.
- `src/chain/pow.rs:58-83` implements canonical `target_bytes_to_bits`.
- `src/chain/pow.rs:101-115` implements `bits_within_pow_limit` and rejects zero/invalid/above-limit targets.
- `src/params/mod.rs:41-48` defines `POW_LIMIT_BITS`, `LWMA_WINDOW`, and solve-time clamp parameters.

Security questions:

- Are non-canonical encodings impossible to use when `expected_bits` is enforced exactly?
- Do all paths reject the sign-bit mantissa case and exponent overflow?
- Do fallback/recovery paths also require the expected compact value, not just `bits_within_pow_limit`?

Related finding:

- `flaws/block-only-recovery-bypasses-difficulty-validation.md`

## 4. Hash-target comparison and PoW check

Why it matters:

The core PoW validity rule is `hash <= target`, with both values interpreted in the same byte order. Off-by-one or endian mistakes can change difficulty by large factors.

Source references:

- `src/chain/pow.rs:119-143` constructs `PowTarget` from compact bits.
- `src/chain/pow.rs:145-161` compares the 32-byte hash to the target, using a high-128-bit fast path and full 256-bit byte comparison on equality.
- `src/chain/pow.rs:164-176` exposes `pow_ok_strict` / `pow_ok`.
- `src/chain/index.rs:160-163` calls `pow_ok` as part of canonical header admission.
- `src/net/node.rs:3899-3903` rejects gossiped/response headers that fail preliminary PoW/universe checks.
- `src/net/node.rs:4190-4194` rejects received blocks whose headers fail preliminary PoW/universe checks.

Security questions:

- Is the hash byte order consistently big-endian for comparison everywhere?
- Are preliminary network checks always followed by full consensus `index_header` checks?
- Are stored/served blocks guaranteed to have passed body validation, not just header PoW?

Related finding:

- `flaws/invalid-blocks-stored-and-served-before-validation.md`

## 5. Per-block work and cumulative chainwork

Why it matters:

Fork choice depends on cumulative work. If work calculation overflows, saturates, or is computed from non-consensus bits, an attacker can distort chain selection.

Source references:

- `src/chain/pow.rs:178-199` computes per-block work as `floor(2^256 / (target + 1))`, clamped to `u128`.
- `src/chain/index.rs:165-171` adds per-block work to the parent chainwork using `saturating_add`.
- `src/chain/index.rs:12-20` stores `chainwork` in `HeaderIndex` as `u128`.
- `src/chain/reorg.rs:40-46` compares chainwork and then uses lowest hash as an equal-work tie-break.
- `src/chain/reorg.rs:1122-1131` uses that comparator to decide whether to reorg.

Security questions:

- Is `u128` sufficient for all expected network lifetime/difficulty regimes?
- What happens when chainwork saturates?
- Should an equal-work candidate ever displace the current active tip?
- Are all chainwork values derived only from fully validated expected bits?

Related findings:

- `flaws/equal-work-reorg-tiebreak.md`
- `flaws/block-only-recovery-bypasses-difficulty-validation.md`

## 6. Difficulty adjustment / LWMA expected bits

Why it matters:

The difficulty adjustment function is the rule that keeps mining expensive over time. Any path that accepts headers without matching `expected_bits` can accept cheap work.

Source references:

- `src/chain/pow.rs:201-316` implements strict LWMA `expected_bits`.
- `src/chain/pow.rs:221-227` bounds the LWMA history window.
- `src/chain/pow.rs:270-276` computes clamped per-block solve times.
- `src/chain/pow.rs:282-290` averages solve time and adjusts the target.
- `src/chain/pow.rs:292-309` clamps the resulting target to the PoW limit and canonicalizes bits.
- `src/chain/index.rs:150-158` enforces `hdr.bits == expected_bits(...)` during normal header admission.
- `src/params/mod.rs:19`, `src/params/mod.rs:44-48` define `TARGET_BLOCK_SECS`, `LWMA_WINDOW`, and `LWMA_SOLVETIME_MAX_FACTOR`.

Security questions:

- Are timestamp manipulation bounds strong enough for LWMA?
- Does every header acceptance path enforce exact `expected_bits`?
- Are historical ancestors required and immutable for expected-bits calculation?
- Can recovery or blocks-only rebuild compute work from self-declared bits without checking LWMA?

Related finding:

- `flaws/block-only-recovery-bypasses-difficulty-validation.md`

## 7. Timestamp consensus rules and wall-clock dependence

Why it matters:

Timestamps feed difficulty. Too-loose rules enable difficulty manipulation; too-strict local-clock rules can split nodes by clock skew.

Source references:

- `src/params/mod.rs:57-59` defines `MAX_FUTURE_DRIFT_SECS`, `MTP_WINDOW`, and `MIN_BLOCK_SPACING_SECS`.
- `src/chain/time.rs:20-26` reads local system time in `now_secs`.
- `src/chain/time.rs:27-53` computes median time past over indexed headers.
- `src/chain/index.rs:118-147` enforces min spacing, MTP, and local-wall-clock future drift during header admission.
- `src/chain/mine.rs:169-207` chooses local block timestamps to satisfy those rules.
- `src/chain/pow.rs:270-290` feeds header timestamp deltas into LWMA.

Security questions:

- Should future-time violations be deferred and rechecked later rather than treated as permanent invalidity?
- Can miners push timestamps to manipulate LWMA despite clamping?
- Do local wall-clock differences cause inconsistent header admission?

Related finding:

- `flaws/header-validity-depends-on-local-clock.md`

## 8. Header index as the consensus admission boundary

Why it matters:

`index_header` is the main place where chain identity, parent linkage, timestamps, difficulty, PoW, and chainwork are checked together. Any bypass creates a parallel consensus implementation.

Source references:

- `src/chain/index.rs:82-185` implements `index_header`.
- `src/chain/index.rs:90-93` returns an existing indexed header idempotently.
- `src/chain/index.rs:107-116` enforces parent/height linkage.
- `src/chain/index.rs:150-171` enforces difficulty/PoW and computes chainwork.
- `src/net/node.rs:3909-3931` calls `index_header` for received header batches.
- `src/net/node.rs:4216-4231` calls `index_header` for received blocks, after raw bytes may already be stored.

Security questions:

- Are there any code paths that select or apply blocks whose headers never passed `index_header`?
- Does recovery rebuild the header index before trusting stored blocks?
- Are indexed headers enough to influence miner behavior before block bodies are validated?

Related findings:

- `flaws/header-only-chainwork-miner-gating.md`
- `flaws/block-only-recovery-bypasses-difficulty-validation.md`

## 9. Mining template construction and stale-template handling

Why it matters:

The local miner should only mine valid blocks on the current best chain. Template construction must agree with consensus validation, particularly timestamp, bits, size, fees, merkle root, and coinbase rules.

Source references:

- `src/chain/mine.rs:93-118` constructs a coinbase that commits height in script_sig and locktime.
- `src/chain/mine.rs:169-207` chooses a valid block time according to the same rules as `index_header`.
- `src/chain/mine.rs:209-231` begins block template construction and enforces a byte cap below `MAX_BLOCK_BYTES`.
- `src/chain/mine.rs:418-967` contains `mine_one`, including solving, stale checks, persistence, indexing, and reorg invocation.
- `src/cli/main.rs:1368-1397` gates mining based on peers, tip freshness, and peer chainwork.

Security questions:

- Does the miner stop/resume based on fully validated network state, or only header advertisements?
- Are stale templates discarded if the tip changes during mining?
- Is local miner behavior stricter than consensus validation, creating assumptions attackers do not need to follow?

Related findings:

- `flaws/header-only-chainwork-miner-gating.md`
- `flaws/tip-freshness-spoofing.md`
- `flaws/coinbase-uniqueness-not-enforced.md`

## 10. Block body validation versus header validation

Why it matters:

PoW only commits to the header. The header's merkle root and the full block body must be validated before the block is considered usable, relayed as good, or selected as canonical.

Source references:

- `src/state/utxo.rs:165-172` declares `validate_and_apply_block`.
- `src/state/utxo.rs:173-187` checks empty block, transaction count, and serialized block size.
- `src/state/utxo.rs:189-190` validates the header merkle commitment.
- `src/state/utxo.rs:192-200` rejects duplicate txids within a block.
- `src/state/utxo.rs:203-221` validates coinbase position/shape and conditionally height-prefix rule.
- `src/state/utxo.rs:244-297` validates and applies non-coinbase transactions.
- `src/state/utxo.rs:323-349` checks coinbase reward+fees and inserts the coinbase UTXO.
- `src/chain/reorg.rs:1243-1248` applies blocks during reorg via `validate_and_apply_block`.
- `src/net/node.rs:4202-4214` stores raw block bytes before full body validation.
- `src/net/node.rs:4735-4754` serves any stored block by hash.

Security questions:

- Can invalid block bodies persist in the main block store?
- Can the node serve invalid blocks to peers before validation?
- Does every canonical-tip update require both header and body validation?

Related finding:

- `flaws/invalid-blocks-stored-and-served-before-validation.md`

## 11. Coinbase uniqueness and UTXO identity

Why it matters:

If two blocks create the same coinbase txid/outpoint, UTXO state and undo logs can be corrupted. PoW miners are adversarial and are not required to follow local miner conventions unless consensus enforces them.

Source references:

- `src/chain/mine.rs:93-118` local miner commits height into coinbase script_sig and locktime.
- `src/state/utxo.rs:18-24` defines `COINBASE_HEIGHT_PREFIX_ACTIVATION_HEIGHT = u64::MAX`, disabling enforcement.
- `src/state/utxo.rs:214-221` only enforces the coinbase height prefix after activation.
- `src/state/utxo.rs:338-349` inserts the coinbase outpoint without checking for preexistence.
- `src/state/utxo.rs:368-378` undo deletes created outpoints and restores spent outpoints.
- `src/crypto/mod.rs:43-68` implements `txid`, including script_sig treatment relevant to uniqueness assumptions.

Security questions:

- Is coinbase uniqueness a consensus rule or just local miner behavior?
- Can a miner repeat an identical coinbase across blocks with the same reward+fees?
- Does UTXO insertion reject overwriting an existing outpoint?

Related finding:

- `flaws/coinbase-uniqueness-not-enforced.md`

## 12. Fork choice and reorg execution

Why it matters:

Fork choice decides which valid chain becomes canonical. The implementation must choose by validated cumulative work, avoid equal-work churn, reject known-bad branches, and recover safely from interrupted reorgs.

Source references:

- `src/chain/reorg.rs:36-46` defines the candidate comparator: higher chainwork, then lower hash.
- `src/chain/reorg.rs:399-407` stores bad-block markers.
- `src/chain/reorg.rs:1070-1073` rejects a bad `new_tip` in normal `maybe_reorg_to`.
- `src/chain/reorg.rs:1122-1131` applies the fork-choice comparator before reorging.
- `src/chain/reorg.rs:1150-1158` rejects bad/missing blocks on the apply path.
- `src/chain/reorg.rs:1196-1268` performs journaled undo/apply.
- `src/chain/reorg.rs:1273-1283` marks a branch bad when applying it fails.
- `src/chain/reorg.rs:783-1063` performs crash recovery.

Security questions:

- Should equal chainwork trigger a reorg from the current tip?
- Are bad markers checked in all normal and recovery fork-choice paths?
- Does recovery select only body-validated, header-validated, non-bad chains?

Related findings:

- `flaws/equal-work-reorg-tiebreak.md`
- `flaws/recovery-ignores-bad-block-markers.md`

## 13. Recovery and block-store fallback paths

Why it matters:

Crash recovery runs at startup and can become a parallel consensus path. It must not accept stored data more weakly than normal network admission.

Source references:

- `src/chain/reorg.rs:154-165` `header_min_valid` checks only hash/key match, bits within limit, and PoW under self-declared bits.
- `src/chain/reorg.rs:212-287` `best_tip_from_blocks_only` walks stored blocks and computes a best tip without requiring full `index_header` validation.
- `src/chain/reorg.rs:290-311` `best_tip_with_block_bytes` chooses the highest-work indexed block that has bytes.
- `src/chain/reorg.rs:634-654` `can_rebuild_to_tip` checks block-byte presence.
- `src/chain/reorg.rs:657-678` `rebuild_state_to_tip` clears state and reapplies blocks.
- `src/chain/reorg.rs:709-746` `pick_best_rebuildable_tip` selects the recovery candidate.
- `src/chain/reorg.rs:749-777` `recover_journal_less` runs journal-less recovery.

Security questions:

- Does blocks-only recovery enforce genesis identity, expected difficulty, and timestamp rules?
- Does recovery ignore known-bad tips or ancestors?
- Can poisoned `db.blocks` entries affect recovery selection?

Related findings:

- `flaws/block-only-recovery-bypasses-difficulty-validation.md`
- `flaws/recovery-ignores-bad-block-markers.md`

## 14. P2P header and block admission

Why it matters:

Peers are adversarial. P2P code decides which untrusted headers/blocks enter local stores, influence peer work, affect miner gating, and get relayed.

Source references:

- `src/net/proto.rs:5-13` defines sync requests, including `GetTip`, `GetHeaders`, `GetHeadersByLocator`, and `GetBlock`.
- `src/net/proto.rs:15-38` defines sync responses, including `Tip`, `Headers`, and `Block`.
- `src/net/node.rs:3888-4018` handles received header batches, indexes headers, updates best header work, queues missing blocks, and updates `peer_work`.
- `src/net/node.rs:4110-4249` handles received block responses, stores block bytes, indexes headers, and updates peer metrics.
- `src/net/node.rs:4735-4754` serves stored blocks by hash.
- `src/net/node.rs:3738-3761` handles peer tip advertisements and freshness state.
- `src/cli/main.rs:1368-1397` uses network peer/tip/work state to decide whether mining is allowed.

Security questions:

- Can header-only chainwork influence local mining or peer choice before body validation?
- Are invalid body bytes quarantined or stored in the same tree used for serving blocks?
- Is tip freshness tied to validated useful work, or can any peer spoof it?
- Are honest peers penalized for not serving blocks they never advertised?

Related findings:

- `flaws/header-only-chainwork-miner-gating.md`
- `flaws/invalid-blocks-stored-and-served-before-validation.md`
- `flaws/tip-freshness-spoofing.md`

## 15. Parameters that are consensus-critical

Why it matters:

Changing these constants after launch is a hard fork or can invalidate historical blocks. They should be treated as consensus data, covered by tests, and versioned deliberately.

Source references:

- `src/params/mod.rs:19` `TARGET_BLOCK_SECS`.
- `src/params/mod.rs:23` `INITIAL_BITS`.
- `src/params/mod.rs:37-42` block size/tx limits and `POW_LIMIT_BITS`.
- `src/params/mod.rs:44-48` LWMA window and solve-time clamp.
- `src/params/mod.rs:57-59` timestamp rules.
- `src/params/mod.rs:71-73` reward schedule.
- `src/params/mod.rs:75-80` genesis hash.

Security questions:

- Are parameter changes gated behind explicit network upgrades?
- Are old blocks still rebuildable after parameter changes?
- Do tests assert the expected genesis hash, initial bits, and difficulty progression?

## Suggested audit/test coverage

High-value tests to add or keep:

1. Compact bits edge cases: zero mantissa, sign bit, exponent overflow, non-canonical encodings, above-limit targets.
2. Header validation: wrong genesis, missing parent, bad parent, bad timestamp, wrong expected bits, invalid PoW.
3. LWMA vectors: deterministic expected-bits values for fixed timestamp/target histories.
4. Fork choice: strictly greater work reorgs; equal-work candidate should not unexpectedly displace active tip unless intentionally specified.
5. P2P poisoning: invalid-body block should not be stored in/served from the trusted block store.
6. Recovery parity: block-only/journal-less recovery should reject the same invalid headers as `index_header`.
7. Bad-block persistence: a branch marked bad must not be selected after restart.
8. Miner gating: header-only or unknown-tip peer state should not suppress/resume mining incorrectly.
9. Coinbase uniqueness: duplicate cross-block coinbase txids/outpoints must be rejected or impossible by construction.
