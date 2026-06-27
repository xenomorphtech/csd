# Invalid blocks are stored and served before full validation

Severity: High

## Summary

The P2P block response path stores raw block bytes after checking only the header hash/PoW/size. It does not validate the block body before persistence. Later, `GetBlock` serves any stored block by hash, and the outbound response filter again checks only header PoW/size, not merkle or transaction validity.

## Impact

A peer can poison a node's persistent block store with invalid block bodies that have valid headers. The victim can then relay those invalid blocks to other peers. This is a persistent invalid-block relay/DoS vector and can also interact with recovery paths that inspect `db.blocks`.

## Evidence

On receiving a requested block, the node computes the header hash and performs only header-level checks before storing:

- `src/net/node.rs:4134-4136` computes the block hash from the header.
- `src/net/node.rs:4165-4171` checks serialized block size.
- `src/net/node.rs:4190-4194` checks header universe/PoW via `accept_header_universe_pow`.
- `src/net/node.rs:4202-4214` inserts the serialized block into `db.blocks`.

Full body validation is not performed on this path before persistence. It is deferred until reorg/application:

- `src/chain/reorg.rs:1243-1248` calls `validate_and_apply_block` while applying a candidate branch.
- `src/state/utxo.rs:189-206` checks the merkle root and coinbase/body constraints.

If header indexing fails after storage, the stored bytes are not removed:

- `src/net/node.rs:4216-4219` attempts `index_header`.
- `src/net/node.rs:4228-4231` handles indexing failure by penalizing the peer and continuing, without deleting `db.blocks[k_block(&bh)]`.

The node serves any stored block by hash:

- `src/net/node.rs:4735-4754` handles `GetBlock` by loading bytes from `db.blocks`, deserializing them, and returning `SyncResponse::Block`.

The outbound response filter still does not validate the body:

- `src/net/node.rs:3708-3717` only re-checks header universe/PoW and size before serving a block response.

## Attack scenario

1. The attacker provides a requested block whose header is valid PoW and whose hash matches the requested hash.
2. The body is invalid: for example, the transaction list does not match the header merkle root, the coinbase value is wrong, or a transaction is invalid.
3. The victim stores the raw block bytes before full validation.
4. Another peer later requests the same hash from the victim.
5. The victim serves the invalid block because `GetBlock` only checks that bytes exist and the response filter only validates the header.

## Recommended remediation

- Validate block body before inserting it into `db.blocks`, at least for merkle commitment, transaction structure, coinbase constraints, and block size.
- If full UTXO validation cannot be run immediately because ancestors are missing, store the block in a separate untrusted quarantine store, not in the canonical raw block store served to peers.
- Do not serve blocks unless they are known body-valid, or at minimum not marked bad and not merely quarantined.
- On `index_header` or body-validation failure after any temporary persistence, delete the untrusted bytes and mark the provider bad for that hash.
