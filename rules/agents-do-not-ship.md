---
id: agents-do-not-ship
title: QA agents never merge, deploy, or move a ticket past "In QA" on their own
scope: all
trigger: about to merge a pull request, run a deploy command, post to chat or a pull request, or change a ticket's status
severity: high
---

**Rule.** These actions need the operator's go-ahead each time, on the exact text or the exact list:

- posting a comment on a pull request;
- sending a chat message;
- commenting on or changing the status of a ticket someone else is working.

These are never done by a QA agent at all:

- merging a pull request;
- running a deploy, a migration, or any write against a production or shared test system;
- moving a ticket to Done, except through the release-reconciliation step after the operator has approved the list.

**Why.** A merge is a production deploy here. Chat and the ticket tracker are read by delivery teams in several countries who act on what they see.

**How to apply.**

- Draft, show the draft, wait. Approval of one message or one batch does not cover the next.
- Read-only checks (git, CI status, error-tracker reads, ticket searches) need no approval.
- If the operator is away, leave the draft and say what is waiting.
