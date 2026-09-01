# Jira Project Profile Contract v1

The profile is the source of truth for project-specific Jira behavior. It must
declare `contract_version: 1`, `project`, supported `issue_types`, allowed
`labels` and `components`, `priority` rules, `assignment`, `readiness_states`,
`parenting`, `dependencies`, the `approval` boundary, and the configured
`transport`.

Use a fixture transport for local tests. The fixture must record intended
operations and return deterministic issue data; it must never contact Jira.
Native Jira APIs or MCP should be preferred in a live environment, with a CLI
adapter only when the native transport is unavailable. Credentials belong in
the environment, never in this skill or its fixtures.
