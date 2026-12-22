---
doc_type: backlog
version: "1.0"
last_updated: 2026-12-21
---

# Backlog

## Current records

Use the [issue tracker](https://github.com/F1R3FLY-io/embers/issues) for open issues and their latest status.
An open issue does not establish a priority, release assignment or deferral.
No approved deferrals were recorded on `main` at the initial review.

## Historical planning notes

The [2025 task list](ToDos.md#historical-source) grouped upcoming work by priority.
These are historical groupings. Confirm scope and ownership before promoting any item.

| Original priority | Area | Topics |
| --- | --- | --- |
| High | API | Agent operations, team management, transfers and the testnet faucet |
| High | Node integration | Read and write nodes, transaction submission, event monitoring and block synchronization |
| High | Tests | Coverage of at least 80%, integration tests, benchmarks and load tests |
| Medium | Documentation | API examples, deployment, troubleshooting and security practices |
| Medium | Infrastructure | Docker images, monitoring, log aggregation and rate limits |
| Low | Enhancements | Caching, WebSockets, an administration dashboard and metrics endpoints |

The source also lists concerns about large datasets, connection pools, documentation gaps and error handling.
The historical coverage target is not a CI gate on this branch.

## Promotion

Check [active tasks](ToDos.md) and [stories](UserStories.md) for duplicates.
Preserve the original identifier and criteria when moving approved work.
Link the new task back to its source and update the [roadmap](roadmap.md) only for confirmed release assignments.

## References

Use the [issue index](ToDos.md#issue-index) to find related work before promotion.
Check [completed tasks](CompletedTasks.md) for earlier decisions.
