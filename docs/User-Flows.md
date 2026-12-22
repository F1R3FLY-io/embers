---
doc_type: user_flows
version: "1.0"
last_updated: 2026-12-21
---

# User flows

These scenarios describe the [integration tests](../packages/embers/tests/api/).
They do not establish test results, product requirements or performance targets.
See the [story index](UserStories.md#planned-stories) for missing links and the [test guide](../README.md#python-tests) for setup.

## Transfer funds

1. The sender transfers funds from a funded wallet to a new wallet.
2. The client waits for synchronization and reads both histories.
3. The [transfer test](../packages/embers/tests/api/wallets/test_transfer.py) checks both transfer records and the recipient balance.

## Create an agent

1. A wallet holder supplies the agent details and code.
2. The client submits the request with a funded wallet.
3. The [creation test](../packages/embers/tests/api/agents/test_create.py) checks the returned agent ID and version.

## Run an agent team

1. The caller deploys the echo graph with a funded wallet.
2. The client runs the team with the prompt `echo`.
3. The [team test](../packages/embers/tests/api/agents_teams/test_run.py) checks for the same response.

## Planned flows

No approved flow IDs or [epic assignments](ToDos.md#active-epics) were present at the initial review.
For new flows, link the related [story](UserStories.md), implementing epic and integration tests.
Retain existing success criteria and mark missing evidence explicitly.
