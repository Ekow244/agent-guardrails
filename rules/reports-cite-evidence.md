---
id: reports-cite-evidence
title: Every claim in a QA report cites evidence; unverified items are labelled
scope: all
trigger: stating that tests pass, a path is covered, a change is safe, or a deploy is healthy
severity: high
---

**Rule.** Each factual claim in a report carries its evidence: a build link, a test name, a `file:line`, a query and its result, or a screenshot path. A claim without evidence is written as **UNVERIFIED**, with what would verify it.

**Why.** A QA report is only useful if the reader can check it in a minute. Several things look like evidence and are not:

- A test command that exits 0 without running anything. (One repository had a make target that did exactly this; the real target had a different name.)
- Lint that never fails a build, so a green build says nothing about lint.
- A test that the suite configuration excludes, or one that is skipped, does not count as coverage.
- A local clone that lags the remote; a diff against a stale branch is the wrong diff.

**How to apply.**

- "Tests pass" needs the CI build URL and result, or the command you ran and the end of its output.
- "Covered by a test" needs the test name and proof it ran (it appears in the test report, or you ran it).
- "No cross-repository impact" needs the search you ran and where.
- Report a failed or skipped check as plainly as a passed one.
