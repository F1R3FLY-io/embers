---
doc_type: user_stories
version: "1.0"
last_updated: 2026-12-21
cross_references:
  - purpose: current
    repository: https://gitlab.com/smart-assets.io/gitlab-profile
    checkout: ../../../SA/top-level-gitlab-profile
    revision: master
    path: docs/common/user-stories-standard.md
    url: https://gitlab.com/smart-assets.io/gitlab-profile/-/blob/master/docs/common/user-stories-standard.md
---

# User stories

## Completed stories

The initial review found no approved completion records for user stories.
The [historical task list](ToDos.md#historical-source) does not identify individual stories or their acceptance criteria.

## Planned stories

No approved story IDs or release assignments were present on `main`.
The following test scenarios can help maintainers reconcile future stories with existing behavior.

| User activity | Observed check in the test suite | Story and epic |
| --- | --- | --- |
| [Transfer funds](User-Flows.md#transfer-funds) | Both histories include the transfer and the recipient balance reflects it. | Unassigned |
| [Create an agent](User-Flows.md#create-an-agent) | The response includes an identifier and version. | Unassigned |
| [Run an agent team](User-Flows.md#run-an-agent-team) | The echo graph returns its input. | Unassigned |

## Story template

| Field | Content |
| --- | --- |
| Story | Original ID and title |
| User need | Persona, goal and benefit |
| Acceptance criteria | Original criteria and a verification method for each |
| Traceability | Source issue, related flow and implementing epic |
| Completion | Verified date and evidence when available |

## Relationship to epics

Link the story to its flow and the [implementing epic](ToDos.md#active-epics). Add the return links.
Only record a completion date after verifying the criteria.

## References

Use the [issue index](ToDos.md#issue-index) to locate the original request.
Keep the evidence in [completed tasks](CompletedTasks.md).
