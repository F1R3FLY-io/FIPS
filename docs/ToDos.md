---
doc_type: todos
version: "1.0"
last_updated: "2026-12-21"
mr_status:
  ready: false
  target_branch: dev
---

# Tasks and Epics

Use the [review matrix](language-integration.md) to record open decisions. A task can close with a documented deferral.

Track [user stories](UserStories.md), [user flows](User-Flows.md), [deferred work](Backlog.md) and [completed work](CompletedTasks.md) separately.

## Active Epics

### EPIC-001 — Language specification review

```yaml
epic_id: EPIC-001
title: "Language specification review"
status: pending
priority: p2
user_story: US-001
user_flow: FLOW-001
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

## Task states

Use `pending` for unclaimed work. Set `in_progress` when an owner records a claim and time.
For `blocked` work, identify the dependency. Record review evidence before marking a task `complete`.
Move a completed epic to the completion record with its review link and accepted revision.
