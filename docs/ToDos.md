---
doc_type: todos
version: "1.0"
last_updated: "2026-12-21"
mr_status:
  ready: false
  target_branch: dev
---

# Specification review tasks

Use the [review matrix](language-integration.md) to record open decisions. A task can close with a documented deferral.

Record decisions in the proposal review. Link each task to the review and the applicable specification revision.

## EPIC-001 — Language specification review

```yaml
epic_id: EPIC-001
title: "Language specification review"
status: pending
priority: p2
created_at: "2026-12-21"
claimed_by: null
claimed_at: null
tasks:
  - id: TASK-001-1
    title: "Review literal conversion rules"
    status: pending
    acceptance:
      - "The comparison separates literal precision, range, arithmetic and casts."
      - "Each proposed change identifies the applicable specification and disposition."
  - id: TASK-001-2
    title: "Review theory conformance evidence"
    status: pending
    acceptance:
      - "The proposal review identifies backend and consumer revisions, supported forms and deferred features."
      - "The record identifies the scope of each channel guarantee."
  - id: TASK-001-3
    title: "Review Protocol 7 compatibility evidence"
    status: pending
    acceptance:
      - "The evidence identifies differential results, genesis identities and per-payer accounting."
      - "The activation decision has a separate status and authority."
```

Keep protocol activation separate from the proposal review.
