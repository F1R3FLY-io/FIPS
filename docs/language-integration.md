# F1R3Lang specification review

This review records questions for [EPIC-001](ToDos.md). Only the applicable specification and recorded approval determine the rule.
Track the reviewed revision, supporting test result, decision and effective protocol separately.

## Numeric literals

The [approved numeric specification](../approved/2025-11-13-Numeric-Types/Numeric%20Types.md) describes fixed-point notation, floating-point types and explicit casts.
Review literal conversion separately from arithmetic and casts.

| Case | Evidence to request | Decision |
| --- | --- | --- |
| Fixed-point precision | Exact, padded and excess digits for each sign | Confirm the documented compiler rule for excess digits. |
| Floating-point range | Finite boundaries for each supported width and the default type | Decide how a finite decimal outside the target range is handled. |
| Resource limits | Supported input and output bounds for each protocol | Identify the authority for the limits and the diagnostic. |

Compare direct source with each supported theory carrier. Propose an amendment if the review requires a change to approved semantics.

## Theory conformance

Use the open [MeTTaIL proposal](https://github.com/F1R3FLY-io/FIPS/pull/22) for review comments.
The table below proposes implementation evidence for the proposal author.

| Proposal section | Evidence |
| --- | --- |
| III.4 and III.5 | Declared carrier, accepted form, canonical value and readback for direct values and constructor arguments |
| III.6.4 | Admission, reload and replay decisions for each supported grammar and explicitly refused form |
| IV.6 | Guard evaluation results for supported values, including bindings and holes |
| IX.6 | Mapping between source-language sort rules and reflected channel guarantees, with their respective scopes |

Include the parser, backend and consumer revisions. Identify deferred features and list any compatibility restrictions for persisted data.
The reflected channel requirements and source-language sort checks need independent evidence.

## Protocol 7

Use the [proposed D-08 evidence](../under-review/2026-11-25-Casper-Protocol-7/2026-11-25-Casper-Protocol-7.md#proposed-evidence-for-d-08) to review the compatibility submission.
Record the reviewer decision separately from the executable test results.
