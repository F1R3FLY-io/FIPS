---
cross_references:
  - purpose: evidence
    repository: https://github.com/F1R3FLY-io/f1r3node-rust
    checkout: ../../../f1r3node-rust
    revision: 3cc796622b5e21086d7b30d33818425fa1293458
    path: docs/casper/CONSENSUS_PROTOCOL.md
    url: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/docs/casper/CONSENSUS_PROTOCOL.md
  - purpose: evidence
    repository: https://github.com/F1R3FLY-io/f1r3node-rust
    checkout: ../../../f1r3node-rust
    revision: 3cc796622b5e21086d7b30d33818425fa1293458
    path: casper/src/rust/equivocation_detector.rs
    url: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/casper/src/rust/equivocation_detector.rs
  - purpose: evidence
    repository: https://github.com/F1R3FLY-io/f1r3node-rust
    checkout: ../../../f1r3node-rust
    revision: 3cc796622b5e21086d7b30d33818425fa1293458
    path: casper/src/rust/validate.rs
    url: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/casper/src/rust/validate.rs
  - purpose: evidence
    repository: https://github.com/F1R3FLY-io/f1r3node-rust
    checkout: ../../../f1r3node-rust
    revision: 3cc796622b5e21086d7b30d33818425fa1293458
    path: casper/src/rust/engine/initializing.rs
    url: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/casper/src/rust/engine/initializing.rs
  - purpose: evidence
    repository: https://github.com/F1R3FLY-io/f1r3node-rust
    checkout: ../../../f1r3node-rust
    revision: 3cc796622b5e21086d7b30d33818425fa1293458
    path: models/src/main/protobuf/CasperMessage.proto
    url: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/models/src/main/protobuf/CasperMessage.proto
  - purpose: evidence
    repository: https://github.com/F1R3FLY-io/f1r3node-rust
    checkout: ../../../f1r3node-rust
    revision: 3cc796622b5e21086d7b30d33818425fa1293458
    path: docs/casper/design/decision-ledger/03-fork-choice-certified-context.md
    url: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/docs/casper/design/decision-ledger/03-fork-choice-certified-context.md
  - purpose: evidence
    repository: https://github.com/F1R3FLY-io/f1r3node-rust
    checkout: ../../../f1r3node-rust
    revision: 3cc796622b5e21086d7b30d33818425fa1293458
    path: docs/casper/design/decision-ledger/09-slashing-authorization.md
    url: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/docs/casper/design/decision-ledger/09-slashing-authorization.md
  - purpose: evidence
    repository: https://github.com/F1R3FLY-io/f1r3node-rust
    checkout: ../../../f1r3node-rust
    revision: 3cc796622b5e21086d7b30d33818425fa1293458
    path: docs/casper/design/decision-ledger/01-protocol-version-authority.md
    url: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/docs/casper/design/decision-ledger/01-protocol-version-authority.md
---

# Validator Recovery Commitments

Semyon Novikov (@semyon-dev)
2026-11-29

## Summary

A validator that restores its last finalized state from peers loses its own unfinalized blocks.
If it proposes before it learns its last signed block, it reuses a sequence number that the
network already has. Peers treat the two blocks as an equivocation and slash the validator.

This proposal lets peers attest the last block they saw from a validator. A quorum of signed
attestations forms a recovery certificate. The restored validator uses the certificate to fetch
its last block, insert it into its DAG, and continue from it. The certificate also lets the
shard mark blocks that arrive after the recovery and do not descend from the recovery block as
stale. A stale block is ignored. It is not equivocation evidence, and it is not slashable.

The proposal follows the direction that `@metaweta` described in
[PR #1083][pr1083]. It replaces the operator confirmation in that pull request for the common
case. The operator confirmation stays available as a fallback when no quorum can attest the
lost block.

The work has two phases:

- **Phase 1, non-consensus.** Add attestations, certificate assembly, and block fetch. Keep the
  current block format and slashing rules. This phase removes the manual step when a quorum saw
  the lost block.
- **Phase 2, consensus.** Add the certificate to the block and the stale-block rule. This phase
  needs a new protocol version and a fresh genesis or a coordinated upgrade.

## Motivation

### The failure

A validator V signs block `B_n` at sequence number `n`. The block is not finalized. V loses its
data volume and starts from an empty volume. The node restores the last finalized state (LFS)
from peers. The restored DAG holds the LFS anchor and its ancestry. It does not hold `B_n`.

The proposer computes the next sequence number from the local DAG:
`next_seq_num = max_seq_nums[V] + 1`. Without `B_n`, `max_seq_nums[V]` is `n - 1`, so the next
block gets sequence number `n` again. The network now holds two different blocks signed by V at
sequence number `n`. Every validator issues a slashing deploy. V loses its bond.

The failure does not need a fast restart. Any own block above the last finalized block is
enough, and an active validator normally has such blocks. A lost or corrupt volume, or a move
to a new host, can slash an honest validator.

The node cannot take the sequence number from peer blocks. `Validate::sequence_number` requires
the creator's own justification to be the block with the previous sequence number. The node
must hold `B_n` before it proposes `B_n+1`.

### Why the operator confirmation is not enough

[PR #1083][pr1083] holds proposals after a peer restore until an operator writes a confirmation
file. The file names either the exact last signed block or `first-use`. The mechanism prevents
the equivocation. It has four limits:

1. **It needs the complete signing history.** After a hard-drive failure, the operator may not
   have the last signature, including blocks that were signed but not published. The key then
   stays blocked, which is the exact case the fix must handle.
2. **It is manual for every restore.** A fresh shard, a new joiner, and every recovery need an
   operator action. The production shard tooling (`shardctl`, the compose files, and the
   joiners) does not create the file, so validators in a new shard remain held.
3. **It trusts the operator.** The network has no on-chain evidence that the checkpoint is
   correct or complete.
4. **It does not cover a rollback to an older intact volume.** The node has an approved block,
   so no restore marker exists. The node can reuse a sequence number that it already signed.

The operator confirmation is a useful emergency fallback. It is not the general recovery rule.

## Goals and non-goals

### Goals

- Let a restored validator resume from its true last block when a quorum of peers saw that
  block.
- Prevent slashing of an honest validator when a block that only a minority saw arrives after
  the recovery.
- Keep safety under the shard's configured fault-tolerance threshold.
- Avoid a clock comparison. The protocol uses signed statements and DAG ancestry only.
- Keep the recovery path inside the unfinalized window. The last finalized state remains the
  base for LFS.
- Provide a path that works without an operator who holds the signing history.

### Non-goals

- Recover blocks below the LFS anchor. LFS already provides that state.
- Detect a key that two processes use at the same time. The operator must ensure exclusive use.
- Detect a volume rollback to an older intact state. That needs a separate signed checkpoint or
  a trusted monotonic counter.
- Change the bond, epoch, or reward rules.
- Replace the existing equivocation proof for blocks outside a recovery.

## Background

The node uses CBC Casper with LMD GHOST. A block has a sender, a sequence number, a list of
justifications, and a signature. The DAG indexes blocks by `(sender, seq_num)`. An equivocation
is two distinct blocks signed by one sender at one sequence number. The node stores the pair
and a bonded proposer turns it into a `SlashDeploy`.

The LFS restore installs an approved block and its ancestry. The restored node can validate new
blocks and receive blocks from peers, but it does not hold its own blocks above the anchor. The
proposer gate in PR #1083 detects this condition. The current gate opens only after an operator
confirmation.

The certified context rule requires one latest-message slot per active validator. A recovery
rule must keep that projection deterministic. A stale block must not occupy a slot, and a
recovery block must occupy the slot of its sender once it is valid.

## Specification

### Terms

- **Target validator** `V`: the validator that lost its state.
- **Attestation**: a signed statement by a peer P that P validated and stored block `B_n` from
  V at sequence number `n`.
- **Recovery certificate** `RC`: a set of attestations for the same `(V, n, B_n)` whose signers
  hold at least the quorum stake in the bond set that applies to `B_n`.
- **Recovery block** `R`: a block signed by V at sequence number `n + 1` that cites `B_n` as its
  own justification and carries `RC`.
- **Recovery scope**: the sequence range `[0, n]` for V. Blocks in this range that are not
  `B_n` or an ancestor of `B_n` are stale.
- **Stale block**: a block from V that the recovery rule excludes from the DAG projection. A
  stale block is not equivocation evidence.

### Attestations

A bonded validator P creates an attestation only after it validates `B_n` and stores the block
body. The attestation payload is:

```
chain_id, validator = V, seq_num = n, block_hash = B_n, recovery_id
```

`recovery_id` is a random 128-bit value chosen by V for one recovery attempt. P signs the
domain-separated hash of the payload with its validator key. P stores the latest attestation per
target validator. P serves the attestation on request.

The `recovery_id` binds the attestation to one recovery attempt. A replay of an old attestation
does not help another recovery. P must not sign an attestation for a block it did not validate.

Only bonded validators attest. Observers do not have stake and cannot contribute to the
certificate.

### Recovery certificate

`RC` is valid when all of these conditions hold:

1. Every attestation has a valid signature from a distinct validator in the bond set that
   applies to `B_n`.
2. The attestations name the same `(V, n, B_n, recovery_id)`, the same `chain_id`, and the same
   shard.
3. The sum of the signers' stake is at least the quorum threshold. The threshold is the
   shard's fault-tolerance threshold: the smallest stake weight that exceeds `1 - FTT` of the
   total active stake. With the common `FTT = 1/3`, the threshold is more than two thirds.
4. The bond set reference matches `B_n`. The certificate names the epoch or floor hash that
   fixes the bond set. A verifier recomputes the set from the block state or from the last
   finalized state that precedes `B_n`.
5. `B_n` is at or above the node's LFS anchor for V. If `B_n` is below the anchor, the anchor
   or a later own block already supersedes it, and the certificate is not needed.

The certificate is bound to one `recovery_id` and one target block. It is not a general proof
of stake.

### Recovery procedure

1. V restores from peers and enters the recovery state. It does not propose.
2. V sends a `RecoveryAttestationRequest` with `V`, its LFS anchor, and a new `recovery_id` to
   its connected peers.
3. Each peer returns its latest attestation for V, or a `NoAttestation` response. A peer that
   holds a block from V above the anchor also returns the block hash and sequence number.
4. V verifies the signatures and the stake. V selects the highest `(n, B_n)` that reaches the
   quorum threshold. If two different blocks at the same `n` both reach the threshold, V has
   proof of equivocation. V must not recover; it reports the evidence.
5. If a peer reports a higher block that is not in the certificate, V requests and validates
   that block first. A higher block from a single peer is not trusted, but its body is
   self-verifying. If the block is valid, V uses it instead of the certificate target.
6. V fetches `B_n` and its missing ancestors by hash through the existing block request path.
   V validates the chain and inserts it into the DAG.
7. V builds `R` at `n + 1`, cites `B_n` as its own justification, includes `RC`, and proposes
   normally. The existing proposal constraints still apply.

The node does not open the gate on a timeout. A missing quorum is a liveness condition, not a
safety condition. The operator confirmation from PR #1083 remains an explicit fallback.

### Recovery block

`R` is a normal block with one new header field, `recovery_certificate_hash`, and the
certificate itself in the block body or in a side artifact. `R` is valid only when:

1. `R.sender = V` and `R.seq_num = n + 1`.
2. `R` cites `B_n` in its justifications for V.
3. `RC` is valid for `(V, n, B_n)`.
4. `B_n` is in the DAG and is the latest valid block for V below `R`.
5. `R.header.version` is a protocol version that supports recovery.
6. The node has no finalized block from V above `n` that conflicts with `R`.

The certificate can be included directly or referenced by hash. A direct inclusion costs one
signature per attesting validator. A hash reference keeps the block small but adds a fetch
dependency. The choice is an open question.

### Stale-block rule

After a valid `R` for V is in the DAG, the node classifies a block `X` from V as stale when:

- `X.seq_num <= n` and `X` is not `B_n` or an ancestor of `B_n`; or
- `X.seq_num > n` and `X` does not descend from `R`.

The stale check runs before equivocation detection, at the same validation stage as the shard
and chain checks. A stale block is dropped. It is not inserted into the `(sender, seq_num)`
index, it is not stored as an equivocation pair, and it is not slashable.

A block that descends from `R` follows the normal rules. If two such blocks have the same
sequence number, the normal equivocation rule applies.

If a node accepted a conflicting block before it saw `R`, the node marks that block stale when
`R` arrives. The block leaves the latest-message projection and the fork-choice set. If the
conflicting block is already finalized, `R` is invalid; finality wins. This case can only occur
if a quorum finalized a block that the certificate did not cover, which violates the quorum
assumption. A node that detects it reports a finality conflict and does not reorg.

### Fork choice and finality

`R` is a normal candidate in LMD GHOST. The stale rule removes conflicting blocks from the
projection. The certified context must use the same stale set on every node. The context digest
includes the recovery scope and the certificate target, so two nodes that disagree on stale
blocks fail closed instead of producing different finality verdicts.

A recovery block does not get a special vote weight. The quorum certificate is evidence for the
stale rule, not a finality proof. Finality still comes from the clique oracle.

The recovery scope ends when V's next block that descends from `R` is finalized, or after a
configured number of epochs. After that, the stale classification is permanent for the covered
sequence range. A later recovery needs a new certificate at a higher `n`.

### Lifecycle

- **Start.** V enters recovery after an LFS restore, or after a restart with a pending recovery
  marker. The marker is local and is not the certificate.
- **Collect.** V retries attestation requests with backoff while it has fewer than a quorum of
  responses.
- **Recover.** V fetches the certified chain and proposes `R`.
- **Confirm.** Peers validate `R`, apply the stale rule, and include `R` in the projection.
- **End.** The scope ends at the configured boundary. The certificate and the stale records are
  retained for the retention window.

A restart during recovery preserves the marker and the collected attestations. A new LFS starts
a new recovery with a new `recovery_id`.

### Wire format

Add two packet types to `CasperMessage.proto`:

- `RecoveryAttestationRequestProto`: `chain_id`, `target_validator`, `anchor_hash`,
  `anchor_height`, `recovery_id`.
- `RecoveryAttestationResponseProto`: `attestation` or `no_attestation`, plus the peer's latest
  block for the target when it is above the anchor.

Add a certificate type:

- `RecoveryCertificateProto`: `target_validator`, `seq_num`, `block_hash`, `recovery_id`,
  `bond_set_reference`, and a repeated `AttestationProto`.
- `AttestationProto`: `validator`, `signature`, `algorithm`.

The certificate hash goes into the block header for the next protocol version. The certificate
bytes travel in the block body or in a side channel keyed by the hash.

Unknown packet types are ignored or dropped by older nodes. A Phase 1 node that receives no
attestations falls back to the existing behavior.

### Storage and API

- Store the latest attestation per target validator in the block store or a dedicated
  attestation store.
- Store the certificate and the stale set with the recovery block.
- Expose the recovery state through `/api/status` and an admin endpoint: target validator,
  recovery ID, certified block, collected stake, missing stake, and the stale set.
- Accept an operator confirmation through the same admin endpoint for the fallback path.
- Add metrics for attestation requests, responses, quorum progress, recovery time, stale blocks
  dropped, and finality conflicts.

## Safety argument

Assume fewer than the fault-tolerance threshold of the stake is Byzantine. A quorum certificate
contains at least one honest attestation.

1. **No honest validator builds on an old block when a quorum saw a newer one.** If a block
   `B_m` with `m > n` was seen by a quorum, at least one honest peer holds it and returns it in
   the attestation exchange. V fetches and validates it. V does not recover to `B_n`.
2. **A block seen only by a minority cannot be finalized.** Finality needs a quorum. If such a
   block arrives after `R`, the stale rule ignores it. It cannot cause a slash or a conflicting
   finalization.
3. **A forged certificate fails.** An attacker cannot produce valid signatures from honest
   validators. A certificate without quorum stake is rejected.
4. **Two certificates at one sequence number are evidence.** If two different blocks at the
   same `(V, n)` each have a quorum, their signer sets intersect in at least one honest
   validator. That validator signed two attestations for the same target and sequence number,
   which is provable equivocation. The node rejects the recovery and reports the evidence.
5. **Finality wins.** A valid `R` cannot conflict with a finalized block from V above `n`. The
   validation rule rejects it.

The design relies on the standard quorum intersection assumption. It does not rely on clocks,
operator honesty, or the completeness of a local signing history.

## Liveness and failure modes

- **No quorum response.** V stays in recovery. It retries with backoff. An operator can use the
  fallback confirmation, or wait for more peers.
- **Quorum, but the block body is unavailable.** V asks the attesting peers for the block. If no
  peer serves it, V stays in recovery. A quorum attestation implies that at least one honest
  peer stored the block; a retention failure is an operational defect.
- **Peer churn.** V collects attestations from the peers it can reach. A later peer can add to
  the certificate until the quorum is reached.
- **Bond set changes.** The certificate uses the bond set at `B_n`. A recovery block across an
  epoch boundary must use the bond set of `B_n`, not the current set. The validator set change
  is part of the certified context.
- **Certificate size.** A large validator set makes a direct certificate large. The protocol
  needs a bound, a side artifact, or signature aggregation.
- **Request flood.** Peers rate-limit attestation requests and sign at most one attestation per
  `(target, recovery_id)`.
- **Offline operator.** The fallback confirmation still needs an operator. The main path does
  not.

## Security trade-offs

The stale rule suppresses some equivocation evidence. A Byzantine V can obtain a certificate for
`B_n`, sign a conflicting block `B_m` for a minority, and then recover to `B_n`. The shard
ignores `B_m`. This is the price of protecting an honest V that lost the same block.

The trade-off is bounded:

- A quorum must attest `B_n`.
- A conflicting block that a quorum saw is found during the exchange, so V cannot recover past
  it.
- A conflicting block that only a minority saw cannot be finalized.
- The suppression applies only to V's own blocks in the recovery scope. It does not affect
  other validators.

The FIP must state this trade-off explicitly. If the community rejects it, the alternative is
the operator confirmation, which has the limits in the motivation.

Phase 1 does not remove the minority-holder risk. It removes the manual step when a quorum saw
the lost block. A block that only a minority saw can still arrive after the Phase 1 recovery and
cause a slash. Phase 2 is required for the full guarantee.

## Protocol version and activation

Phase 2 changes block validity and the block header. It needs a new Casper protocol version. The
current under-review proposal is Casper protocol 7. This proposal asks the maintainers to assign
the next free number and the activation rule.

The activation options are:

1. A fresh genesis, as decision D-01 requires for protocol 7.
2. A coordinated upgrade with a height or epoch boundary, if the maintainers define one.

Phase 1 does not change block validity. It can ship as an ordinary node feature. A mixed network
works because a node that does not receive attestations keeps the current hold and falls back to
the operator confirmation.

## Implementation plan

### Phase 1: attestation and fetch

- Add the request and response messages, packet tags, and transport methods.
- Add the attestation store and signing path.
- Add the requester, quorum check, and highest-block selection.
- Fetch the certified block and its ancestors through the existing block request path.
- Replace the operator-file gate with a recovery state: hold until the certified own block is
  in the DAG. Keep the operator confirmation as a fallback.
- Add `/api/status` and admin visibility.
- Tests: quorum, no quorum, forged attestation, stale recovery ID, minority block, missing body,
  epoch boundary, restart during recovery, unbonded validator.

Phase 1 has no consensus change. It removes the manual step when a quorum saw the block.

### Phase 2: certificate and stale rule

- Add the certificate field and the recovery block validation.
- Add the stale classification before equivocation detection.
- Update the certified context, fork choice, and finality projection.
- Update `NeglectedEquivocation` and the slashing dispatcher to ignore stale blocks.
- Add the certificate to the block, or add the side-artifact fetch.
- Add formal models: TLA+ for quorum, stale sets, and finality; Rocq lemmas for certificate
  validity and stale classification.
- Tests: delayed minority block, two certificates, finalized conflict, Byzantine peer,
  certificate replay, bond-set change, recovery across epochs, certificate size bound.
- Testbed: `casper-init-stress` slow-validator1 and burst-validator1, plus a partition scenario.
- Soak: the standard 60-hour merge-recovery soak.

### Phase 3: rollout

- Activate the protocol version on a test shard.
- Run the recovery scenarios and compare the results with Phase 1.
- Publish the operator guide and the API reference.
- Decide whether the operator confirmation stays as an emergency fallback.

## Verification plan

### Unit

- Attestation signature and domain separation.
- Certificate threshold with exact integer arithmetic.
- Bond-set lookup at the certified block.
- Replay of an old `recovery_id`.
- Malformed and oversized certificates.
- Stale classification at the boundaries: `n`, `n + 1`, ancestor, descendant.

### Integration

- Four-validator network. V loses its volume, restores, collects a quorum, fetches `B_n`, and
  proposes `n + 1`. No equivocation, no slash, bond preserved.
- The same test with one peer offline. The quorum still forms.
- The same test with a minority-held `B_n+1` delivered after `R`. The block is stale, not
  slashable.
- Two conflicting certificates at one sequence number. The recovery is rejected and the
  evidence is reported.
- A finalized conflicting block. `R` is rejected.
- A Byzantine peer that withholds its attestation. The quorum still forms from honest peers.
- A Byzantine peer that forges a block hash. The fetch fails safely.
- Restart during recovery. The marker and the collected attestations survive.

### Formal

- Extend the TLA+ slashing model with recovery certificates and stale blocks.
- Check: no two conflicting finalized blocks; an honest validator is never slashed for a stale
  block; a quorum certificate cannot be forged.
- Extend the Rocq development with the certificate validity predicate and the stale
  classification.
- Run the differential tests against the current slashing rules.

### Testbed and soak

- `casper-init-stress` with `FILTER=slow-validator1`: the issue scenario.
- `casper-init-stress` with `FILTER=burst-validator1`: the control scenario.
- A partition scenario where a minority holds a block above the certificate.
- The 60-hour merge-recovery soak.

## Open questions

1. Which protocol version and activation rule apply? Fresh genesis or coordinated upgrade?
2. Does the quorum use the shard's exact FTT formula, including withdrawal quarantine stake?
3. Does an attestation count the signer's stake at `B_n` when the signer has since unbonded?
4. How does a verifier obtain the bond set at `B_n` without replaying the block? Is the epoch or
   floor reference enough?
5. Is the certificate included in the block, referenced by hash, or aggregated? What is the
   maximum validator count?
6. Does the recovery handshake need an explicit `RecoveryIntent` and `RecoveryReady` exchange,
   or is the certificate in `R` enough?
7. What happens to a conflicting block that a node accepted before it saw `R`? Is it marked
   stale, quarantined, or left to fork choice?
8. Does the stale rule apply from the first valid `R`, or only after `R` is finalized?
9. How long does the recovery scope last? One epoch, a fixed number of blocks, or until V's
   next finalized block?
10. Can an observer relay attestations, or must every attestation come from a bonded validator?
11. What is the fallback when no quorum exists? Operator confirmation, wait, or manual
    intervention?
12. How does the rule interact with `NeglectedEquivocation` when a stale block is in a block's
    justifications?
13. Do two conflicting attestations from one validator form slashable evidence, or must the
    node hold the two blocks? The current `SlashDeploy` evidence is a block pair.
14. Does Phase 1 alone provide enough value to ship before Phase 2?

## References

- [Issue #1062][issue1062]: the restored-validator equivocation.
- [PR #1083][pr1083]: the operator-confirmation fix and the discussion that led to this proposal.
- [Consensus Protocol][protocol], sections 2, 7, and 9.
- [Equivocation detector][detector] and [validation][validate].
- [Initializing engine][initializing]: the LFS restore path.
- [Casper messages][proto]: the packet types.
- [Certified context][context] and [slashing authorization][slashing] decision records.
- [Protocol version authority][version]: the activation rule.

[issue1062]: https://github.com/F1R3FLY-io/f1r3node-rust/issues/1062
[pr1083]: https://github.com/F1R3FLY-io/f1r3node-rust/pull/1083
[protocol]: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/docs/casper/CONSENSUS_PROTOCOL.md
[detector]: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/casper/src/rust/equivocation_detector.rs
[validate]: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/casper/src/rust/validate.rs
[initializing]: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/casper/src/rust/engine/initializing.rs
[proto]: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/models/src/main/protobuf/CasperMessage.proto
[context]: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/docs/casper/design/decision-ledger/03-fork-choice-certified-context.md
[slashing]: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/docs/casper/design/decision-ledger/09-slashing-authorization.md
[version]: https://github.com/F1R3FLY-io/f1r3node-rust/blob/3cc796622b5e21086d7b30d33818425fa1293458/docs/casper/design/decision-ledger/01-protocol-version-authority.md
