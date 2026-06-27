# Header-only chainwork can stop mining before block validation

Severity: High

## Summary

The node treats header-only chainwork from an untrusted peer as enough to update `best_peer_work`, and the miner gate stops mining whenever `best_peer_work > local_work`. A peer that can deliver a valid-PoW header chain with more work than the victim can therefore suppress local mining even if the corresponding blocks are withheld or invalid.

## Impact

An attacker with a higher-work header fork can make a victim miner idle indefinitely during an eclipse or partial-eclipse situation. The attacker does not need to prove that the fork's block bodies are valid before the miner gate trusts the fork's work. If invalid bodies are later detected, the P2P peer-work state is not cleared as part of the block-application failure path, so the stale header-work can continue to gate mining.

This wastes hashpower and can help an attacker keep a victim off the honest chain.

## Evidence

Header responses are accepted and indexed with only header-level validation:

- `src/net/node.rs:3896-3927` iterates over received headers and calls `index_header`.
- `src/chain/index.rs:150-168` checks difficulty/PoW and computes chainwork.
- `src/chain/index.rs:182-183` persists the `HeaderIndex`.

The peer's advertised work is then updated from those indexed headers, before the corresponding block bodies are validated:

- `src/net/node.rs:3972-3981` updates `peer_tips`, `peer_work`, and `peer_heights` from the last indexed header in the batch.
- `src/net/node.rs:3991-4000` recomputes global `best_peer_work` from those peer header-work values.

The miner gate trusts that header-only `best_peer_work` directly:

- `src/cli/main.rs:1393-1397` computes `sync_close_enough = best_peer_work <= local_work` and refuses to mine when it is false.

Full block/body validation only happens later during reorg/application:

- `src/chain/reorg.rs:1243-1248` loads and applies blocks on a candidate reorg path.
- `src/state/utxo.rs:189-206` validates the merkle commitment and coinbase/body structure.

When a stronger fork later fails to apply, the P2P path logs the error but does not remove the peer's header-work from `peer_work`:

- `src/net/node.rs:2336-2351` calls `maybe_reorg_to` for a stronger downloaded fork and only logs failures.
- `src/chain/reorg.rs:1279-1283` marks the bad block/tip locally, but this bad marker is not propagated back into `peer_work` or miner gating state.

## Attack scenario

1. The victim miner is connected to the attacker, or eclipsed by the attacker.
2. The attacker sends a sequence of valid-PoW headers whose cumulative chainwork exceeds the victim's current local chainwork.
3. The victim indexes the headers and updates `best_peer_work`.
4. The miner loop sees `best_peer_work > local_work` and stops mining.
5. The attacker withholds the corresponding blocks, or serves invalid block bodies. The victim remains gated by header-only work instead of mining.

## Recommended remediation

- Separate “best validated block work” from “best header work”.
- Do not use header-only work to stop mining indefinitely. Require the peer's best work to be backed by fully downloaded and body-validated blocks, or apply a short timeout after which mining resumes.
- On block application failure or bad-tip marking, clear or downgrade the responsible peer's `peer_work`/`peer_tips` and avoid using bad branches for miner gating.
- Consider tracking validation state per header: `header-only`, `block-downloaded`, `body-valid`, `canonical/side-chain-valid`.
