# Equal-work forks can displace the canonical tip via hash tie-break

Severity: Medium

## Summary

The fork-choice comparator `better_candidate` treats a candidate as strictly better when chainwork is equal but the candidate's tip hash is numerically smaller. `maybe_reorg_to` uses this comparator to decide whether to reorg, so an attacker can displace the current canonical tip with an equal-work block simply by grinding for a lower hash.

## Impact

A miner who produces an alternative block with the *same* cumulative chainwork as the current tip can force honest nodes to reorg to it by ensuring its hash is lower. This makes one-confirmation transactions unstable and gives an attacker a cheap, deterministic equal-work reorg primitive. Standard Nakamoto fork-choice keeps the first-seen tip at equal work; here the tip is replaced.

## Evidence

Comparator returns true for equal work with a smaller hash:

- `src/chain/reorg.rs:40-46`:
  - if `cw_a != cw_b` return `cw_a > cw_b`
  - else `hash_lt(hash_a, hash_b)` (smallest hash wins)

Reorg decision uses this comparator:

- `src/chain/reorg.rs:1122-1131` `maybe_reorg_to` returns early only if `better_candidate(new..., old...)` is false. With equal work and a smaller new-tip hash, it proceeds to reorg.

The same comparator drives recovery/best-tip selection:

- `src/chain/reorg.rs:300-307`, `src/chain/reorg.rs:330-337`, `src/chain/reorg.rs:697-705`.

## Attack scenario

1. The current tip is block `X` at height `H` with chainwork `W`.
2. The attacker mines a competing block `Y` at the same height `H` (same parent), also reaching chainwork `W`.
3. The attacker grinds `Y` (e.g., via nonce/extranonce/coinbase variations) until `hash(Y) < hash(X)`.
4. Honest nodes that have `X` as tip receive `Y`, evaluate `better_candidate(Y, X) == true`, and reorg to `Y`, orphaning `X`.

This lets an attacker repeatedly bump the tip at equal work and reverse the most recent block without out-mining the network.

## Recommended remediation

- Use first-seen tie-breaking at equal chainwork: do not reorg away from the current active tip unless the candidate has strictly greater cumulative work.
- A deterministic hash tie-break is acceptable for choosing among *new* candidates not yet adopted, but should not displace an already-active equal-work tip.
- Concretely: in `maybe_reorg_to`, require `new_hi.chainwork > old_hi.chainwork` (strictly) to switch, and only use the hash tie-break for selecting among candidates of equal work that are not the current tip.
