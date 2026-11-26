# Agent guardrails

Sanitised samples of the agent definitions and rules I wrote for LLM agents that do QA and incident triage on a production platform. I built these on my own initiative and use them in my daily work.

The originals name internal systems, hosts and tickets. Those details are replaced here with generic ones; the structure and the rules are unchanged.

## What is here

| File | What it is |
|---|---|
| [agents/incident-triage.md](agents/incident-triage.md) | A read-only investigator for production alarms. It keeps an evidence ledger and classifies each alarm. |
| [rules/reports-cite-evidence.md](rules/reports-cite-evidence.md) | Every claim in a report cites evidence, or is labelled unverified. |
| [rules/signoff-is-human.md](rules/signoff-is-human.md) | An agent's report is input to a human decision and must not read like approval. |
| [rules/agents-do-not-ship.md](rules/agents-do-not-ship.md) | What an agent may never do, and what needs approval each time. |

## The ideas behind them

1. **Separate investigating from acting.** The triage agent can read but cannot post or change anything. A different session checks its claims, and a human approves each outgoing message.
2. **Make every claim checkable.** A claim is verified (with the evidence), unverified (with the command that would settle it) or refuted (kept, with what disproved it). A reader should be able to check a report in a minute.
3. **Find what produces the signal before trusting it.** Many alarms turn out to be artefacts of how a metric is computed. The agent locates the alarm's producer first.
4. **Require two independent sources for a root cause,** and one explicit attempt to refute it.
5. **Things that look like evidence are often not.** A test command that exits 0 without running anything, a green build that never ran lint, a skipped test. The rules list these so an agent cannot report them as proof.
6. **Approval does not carry over.** Approving one message or one batch does not cover the next.

## Format

The files are Markdown with YAML front matter, in the format Claude Code uses for sub-agents and rules.

Daniel Melfah · https://ekow244.github.io/
