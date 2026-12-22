---
doc_type: todos
version: "1.0"
last_updated: 2026-12-21
mr_status:
  ready: false
  target_branch: main
cross_references:
  - purpose: current
    repository: https://gitlab.com/smart-assets.io/gitlab-profile
    checkout: ../../../SA/top-level-gitlab-profile
    revision: master
    path: docs/common/epic-task-structure.md
    url: https://gitlab.com/smart-assets.io/gitlab-profile/-/blob/master/docs/common/epic-task-structure.md
  - purpose: current
    repository: https://gitlab.com/smart-assets.io/gitlab-profile
    checkout: ../../../SA/top-level-gitlab-profile
    revision: master
    path: docs/common/stigmergic-collaboration.md
    url: https://gitlab.com/smart-assets.io/gitlab-profile/-/blob/master/docs/common/stigmergic-collaboration.md
  - purpose: evidence
    repository: https://github.com/F1R3FLY-io/embers
    revision: dfc5f78ee4c256c8181253a80bc5b6b407ed8fc5
    path: docs/ToDos.md
    url: https://github.com/F1R3FLY-io/embers/blob/dfc5f78ee4c256c8181253a80bc5b6b407ed8fc5/docs/ToDos.md
---

# Tasks and epics

## Active epics

The initial review found no active epic records on `main`.
Check the [issue list](https://github.com/F1R3FLY-io/embers/issues) and [open pull requests](https://github.com/F1R3FLY-io/embers/pulls) before claiming work.
Keep issue numbers and acceptance criteria with their original records.
The [roadmap](roadmap.md) lists gaps in release planning.

## Issue index

The following issues were open on 2026-12-21. The groups indicate subjects, not priorities.
Check GitHub for changes to scope, assignments and acceptance criteria.

| Subject | Issues |
| --- | --- |
| Deploy parameters and integration tests | [#189](https://github.com/F1R3FLY-io/embers/issues/189), [#190](https://github.com/F1R3FLY-io/embers/issues/190) |
| Startup, proposals and environment deployment | [#106](https://github.com/F1R3FLY-io/embers/issues/106), [#112](https://github.com/F1R3FLY-io/embers/issues/112), [#120](https://github.com/F1R3FLY-io/embers/issues/120) |
| API errors | [#4](https://github.com/F1R3FLY-io/embers/issues/4), [#27](https://github.com/F1R3FLY-io/embers/issues/27) |
| Synchronization, client and rendering | [#15](https://github.com/F1R3FLY-io/embers/issues/15), [#95](https://github.com/F1R3FLY-io/embers/issues/95), [#101](https://github.com/F1R3FLY-io/embers/issues/101) |
| Choreography and agent images | [#1](https://github.com/F1R3FLY-io/embers/issues/1), [#137](https://github.com/F1R3FLY-io/embers/issues/137) |
| Dependency review | [#132](https://github.com/F1R3FLY-io/embers/issues/132) |

## Coordination

1. Check [stories](UserStories.md), [flows](User-Flows.md), dependencies and existing claims.
2. For an approved epic, use a fenced YAML block with `epic_id`, `title`, `status`, `priority` and `tasks`.
3. Preserve task IDs, criteria and `blocked_by` links. Add the relevant story and `user_flow` references.
4. To claim a pending task, set `status` to `in_progress`. Record a nonpersonal `claimed_by` identifier and a UTC `claimed_at` timestamp.
5. Record blockers, verification results and handoff steps. Use `blocked` when a dependency prevents progress.
6. Set `complete` only after verifying the acceptance criteria. Archive completed epics in [Completed tasks](CompletedTasks.md) with their original identifiers and evidence.

Keep deferred work in the [backlog](Backlog.md).
Use the [Git controls](../AGENTS.md#git-controls) for publication.
The `mr_status` fields describe readiness. They do not authorize a commit or pull request.

## Historical source

The evidence record above preserves the task list from `documentation-update` dated 2025-01-22.
Read the complete snapshot without switching branches.

```sh
git show dfc5f78ee4c256c8181253a80bc5b6b407ed8fc5:docs/ToDos.md
```

That list marked documentation migration, architecture decisions, OpenAPI documentation and coding standards as in progress.
It also listed agent management, wallets, the blockchain client and both synchronization services as in progress.
The snapshot has no epic IDs or task claims.
Some corresponding packages now exist. Their presence alone cannot establish completion.

See the [historical backlog](Backlog.md#historical-planning-notes), [completion record](CompletedTasks.md#historical-record) and [milestones](roadmap.md#historical-milestones).
The example IDs on `feat/rust-node-compatibility` are template values. They do not identify assigned work here.
