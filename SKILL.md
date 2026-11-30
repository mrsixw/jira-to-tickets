---
name: jira-to-tickets
description: Break an approved specification into vertical Jira tickets with acceptance criteria and dependency links, showing a dry-run before creation. Use when the user asks to split a spec or epic into Jira tickets.
---

# Jira to tickets

Turn an approved specification into a small delivery graph. Every ticket must
trace to required behaviour; a standard catalogue is not sufficient evidence.

For every Jira read and write in this workflow, use `jira-access` to select
and authenticate the transport where it is installed; otherwise use the
configured native Jira transport, with a configured CLI adapter as the
fallback.

## Derive the delivery slices

1. Read [the Jira project profile contract], then load the target project's
   profile and confirm its contract version. Take the profile the user names;
   otherwise load the one an installed skill that declares itself the target
   project's profile provider supplies, or the local Jira adapter's. Only when
   none exists, ask the user for one and stay in draft mode.
2. Read the approved specification, repository constraints, and existing Jira
   work. Check for duplicates before proposing new work.
3. Split the work into vertical slices that produce an observable, independently
   verifiable result. Keep enabling work only when a delivery slice genuinely
   depends on it.
4. Give each ticket a clear boundary, source trace, acceptance criteria,
   ownership expectation, validation approach, and blocking relationship.

## Preview, approve, and verify

Show a dry-run table with summary, issue type, parent, scope, evidence,
acceptance criteria, dependencies, and creation order. State assumptions and
unsupported links. Wait for explicit approval of the exact list and hierarchy.

Live reads may use the configured transport; keep every write on fixture or
dry-run transport until approval. Treat create, update, transition,
assign, comment, link, and parent changes as mutations. Descriptions and comments follow
the user's standing rules for issue content and attribution. After approval, create
in dependency order, add only supported relationships, and read the results
back.

Report created keys and URLs, resulting hierarchy, skipped duplicates, partial
failures, and the transport used. Stop on an unexpected mutation result rather
than continuing with a corrupted hierarchy. Do not delete, revert, or re-link
created issues without fresh approval; preserve and report their keys so the
user can decide how to recover.

---

[the Jira project profile contract]: references/jira-profile-v1.md
