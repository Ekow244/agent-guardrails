---
id: signoff-is-human
title: QA sign-off is a human decision; an agent report is input to it
scope: all
trigger: writing a QA report, a recommendation, or anything a reader could take as approval
severity: high
---

**Rule.** An agent never signs off a change. It writes a report that ends in a recommendation ("ready for QA sign-off" or "needs attention") and names the person who decides.

**Why.** Merges deploy to production on a green build. A report that reads like approval gets treated as approval, and nobody checks the things the agent could not see: how it sounds on a real call, how it looks on a real screen, whether the customer asked for this.

**How to apply.**

- Never write "approved", "LGTM", "signed off" or "safe to merge". Write the recommendation and the reasons.
- List what a human still has to check by hand, as numbered steps. An empty list needs a sentence saying why nothing needs checking.
- If you could not verify something, say so in the recommendation line, not only in the body.
- Do not set a pull-request approval, a required status, or a ticket status that means "QA passed".
