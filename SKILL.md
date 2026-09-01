---
name: jira-to-tickets
description: Break an approved specification into vertical Jira tickets with acceptance criteria and dependency links, showing a dry-run before creation.
disable-model-invocation: true
---

# Jira to Tickets

## Workflow

1. Read [the Jira project profile contract](references/jira-profile-v1.md), load the project profile, and confirm its contract version.
2. Inspect the repository and existing Jira work for duplicates and constraints.
3. Draft vertical, independently verifiable tickets with clear ownership and blocking edges.
4. Show a dry-run table containing summary, issue type, parent, scope, evidence, acceptance criteria, and dependencies.
5. Wait for explicit approval of the exact list and hierarchy.
6. Create stories and tasks in dependency order, then add supported parent and blocking links.
7. Report created keys, skipped duplicates, failures, and the transport used.

Do not create tickets merely because they appear in a standard catalog. Every ticket must trace to approved source evidence.

## Safety boundary

Use dry-run mode by default. Treat create, update, transition, assign, comment,
link, and parent changes as mutations requiring explicit approval of the exact
planned operations. A fixture transport is the required seam for local tests.
