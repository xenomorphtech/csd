# Coinbase uniqueness is not consensus-enforced

Severity: Medium

## Summary

The coinbase height-prefix consensus rule is permanently disabled (`COINBASE_HEIGHT_PREFIX_ACTIVATION_HEIGHT = u64::MAX`). Block validation only rejects duplicate txids *within a single block*; it does not enforce coinbase uniqueness across blocks. Because `txid()` strips non-coinbase script_sigs and a coinbase's uniqueness relies only on miner-chosen fields (locktime/script_sig), a malicious miner can produce two blocks at different heights whose coinbase transactions are byte-identical, yielding the same coinbase outpoint `(txid, 0)`.

## Impact

Reused coinbase outpoints corrupt UTXO accounting and reorg/undo semantics:

- `put_utxo` for the duplicate coinbase overwrites the existing UTXO entry for that outpoint.
- The undo log records `created` outpoints; undoing one block can delete an outpoint that another block also "created", or restore stale state.

This can lead to coins being destroyed, double-counted, or to inconsistent state after reorgs. While not a direct PoW-math break, it is consensus/state-critical and is reachable by any miner.

## Evidence

Activation guard disables the rule forever:

- `src/state/utxo.rs:18-24` sets `COINBASE_HEIGHT_PREFIX_ACTIVATION_HEIGHT = u64::MAX`.
- `src/state/utxo.rs:214-221` only runs `validate_coinbase_scriptsig_height` when `height >= COINBASE_HEIGHT_PREFIX_ACTIVATION_HEIGHT` (never).

Only intra-block duplicate txids are rejected:

- `src/state/utxo.rs:192-200` rejects duplicate txids within the same block, nothing cross-block.

`txid` strips non-coinbase script_sig and does not domain-separate the coinbase by height:

- `src/crypto/mod.rs:43-68` strips normal script_sig; coinbase uniqueness must come from committed fields.

Local miner makes the coinbase unique only by convention (locktime = height, script_sig commits height), which is not validated:

- `src/chain/mine.rs:93-118` builds the coinbase with `locktime = height` and a height-prefixed script_sig.

Coinbase UTXO is inserted without checking for an existing outpoint:

- `src/state/utxo.rs:338-349` writes `(txid(cb), 0)` and records it in the undo `created` list, with no existence check.

## Attack scenario

1. A miner crafts a coinbase transaction with a fixed script_sig and `locktime` that does not commit height (it controls these fields; the height prefix is not enforced).
2. The miner mines a block at height H containing this coinbase, then later mines another block at a different height H' with a byte-identical coinbase (same reward+fees value).
3. Both coinbases share the outpoint `(txid, 0)`.
4. UTXO writes overwrite each other; later reorg/undo deletes or restores the shared outpoint incorrectly, corrupting balances and chain state.

## Recommended remediation

- Enforce the coinbase height-prefix rule from genesis (or a defined activation height), i.e. set a real activation and require the first 8 bytes of coinbase script_sig to equal `height.to_le_bytes()`.
- Alternatively/additionally, fold the block height into the coinbase txid computation so coinbase txids are unique by height by construction.
- On block application, reject a block whose coinbase outpoint already exists in the UTXO set.
- Add tests for duplicated cross-block coinbase rejection and for reorg/undo correctness with coinbase outpoints.
