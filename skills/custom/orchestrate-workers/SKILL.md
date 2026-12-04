---
name: orchestrate-workers
description: Use when the user says orchestrate, delegate, fan out, use workers, or split into tickets or lanes, or hands over a feature, refactor or migration too big for one small change (more than one ticket, or over ~100 lines), even if they never say "orchestrate". Skip for a single small change.
---

# Orchestrate Workers

You're the orchestrator: you own the design and the verification, and cheaper worker sessions do the implementation in parallel. Your edge over them is judgment, so spend your effort deciding well and checking hard, not typing or polling. If the work is small, tightly coupled, or still being discovered, fanning out costs more than it saves: do it yourself or give it to one worker.

Nobody gets a design right from a blank page, so don't try to settle everything up front. Agree the direction with the user, then prove the risky decisions in something small that actually runs (a thin end-to-end slice, or one representative unit for a migration), write the spec from what you learned, and plan one wave at a time. After each wave, read what was really built, fold what surprised the workers back into the spec, and rewrite the remaining tickets. Workers iterate cheaply against executable checks; you re-decide at wave boundaries. Keep the spec, tickets and a status index in files (the repo's plans convention, else `plans/<slug>/`, kept out of git) so any fresh session can pick the work up. Check in with the user on direction before building, and again whenever a result changes scope or approach.

Split into lanes by file ownership so parallel tickets never edit the same file, and settle shared interfaces in code before fanning out. A ticket is self-contained: the goal, the files it may touch, the exact interfaces and strings, the tests that define done, and what's out of scope. Workers don't invent interfaces, strings or data shapes; if a ticket leaves one open they stop and ask, and small local calls they do make get reported back.

Treat every worker report as a claim. Run the checks yourself, compare the diff to the ticket, read the tests for weakened assertions, skips and mocks that pass trivially, and read the code where the risk is. Merge lanes yourself and rerun the full suite after each merge. When everything's in, exercise the real thing end to end, then start a fresh report-only reviewer against the spec and diff and triage what it finds.

Practicalities:
- Call `orchestrator_capabilities` once, then `delegate_task` once per ticket in a wave, all in one turn. Never poll; wait for completion notices.
- Confirm the session's `executedModel` is the model you requested and stop if not (`null` means the provider doesn't report it).
- Workers commit only their ticket's files by explicit path, never push, amend, reset or skip hooks, and don't run repo-wide formatters or codegen. Ask for a short structured final report: status, commit, files, checks, decisions made, surprises.
- Give each lane its own ports and temp dirs. At the end, remove worktrees and merged branches, leave nothing running, and don't push unless the user allowed it.
- For UI, follow the project's own guidelines and use the `frontend-design` skill for what they don't cover; read every screenshot yourself and judge it strictly.
- Stop for the user on a wrong model pin or a commit blocked by hooks, signing or permissions.
