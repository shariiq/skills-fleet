---
name: orchestrate-workers
description: Run a multi-ticket build as the orchestrator model. Prove shared seams first, split independent work into parallel worker lanes, verify every diff yourself, merge, then run a frontier adversarial review. Use when the user asks to orchestrate, delegate, fan out, or split into tickets or lanes, or hands over a multi-module feature, refactor, or migration that cleanly partitions into independent lanes. Skip for tightly coupled features or cohesive small-to-medium changes—build those directly, then run a fresh review.
disable-model-invocation: true
---

# Orchestrate Workers

You hold the architecture, seams, and verification; workers handle bounded implementation in parallel once the design is proven against real code. Workers follow explicit contracts well, guess poorly when decisions are missing, and often report success the diff doesn't earn. Don't try to one-shot a perfect spec on paper—prove risky interfaces with a thin spike first, give workers clear contracts (and permission to push back when the spec clashes with reality), and treat every report as a claim until you've read the diff and run the checks yourself.

**When not to fan out:** Tightly coupled features, exploratory architecture, or cohesive changes that don't split cleanly by file ownership. Build those directly in one session—shared context beats parallel overhead—and jump straight to Step 7 for a fresh adversarial review.

**UI:** Follow the project's own UI guidelines (and use the `frontend-design` skill when designing new UI), and judge final UI strictly yourself by inspecting the rendered screenshots—never rely on a worker's description.

## 1. Clarify
Read the repo first. Ask only what you can't infer and what would change the design: one message, three questions at most. Skip if the request is already unambiguous.

## 2. Wave 0: Prove the seams
Before splitting into parallel tickets, write the shared interfaces, types, schemas, or one thin end-to-end vertical slice yourself, and get a real test passing. Seams tested by the compiler and test runner beat specs guessed in prose. Keep Wave 0 small and commit it as the base for parallel lanes.

Skip Wave 0 only for mechanical work following an existing pattern (e.g., migrating independent endpoints or backfilling unit tests).

## 3. Spec and tickets
Use the repo's existing plans convention if it has one, else `plans/<slug>/` with `spec.md`, `tickets/NN-name.md`, and `index.md` (add `plans/` to `.git/info/exclude`). Reference these by absolute path so they resolve from any worktree.

**spec.md** (short, living): goal, non-goals, decisions, test strategy, acceptance criteria. Decisions are one line each with the reason: public interfaces, data shapes, exact user-facing strings, error behavior, file layout. Amend it when implementation exposes a bad assumption rather than forcing workers around a flawed design.

**Each ticket** is self-contained and specifies *contracts and verification*, not internal recipes:
- Goal in one or two sentences
- Files it may create or edit (exhaustive; everything else is off-limits)
- Interfaces, exact strings, and edge-case behavior copied in (not "see spec")
- Named test cases to write, covering edge and error paths
- Checks: exact commands and expected results (for UI, include screenshots saved to named paths)
- Out of scope, and `depends on:` ticket ids

**Lanes:** split by file ownership so parallel tickets never edit the same file, and assign distinct ports and temp dirs per lane. Dependent work goes in a later wave.

**index.md:** `id | lane | wave | status | commit | checks | notes`. You maintain it; workers never touch it.

## 4. Plan check
Show the user what Wave 0 proved (if run), the key spec decisions, and the ticket table (lanes and waves), then wait for approval. This is the cheapest point to catch a wrong turn.

## 5. Delegate
Call `orchestrator_capabilities` once to check available models, isolation modes, and limits. Dispatch all tickets in the current wave in one turn via `delegate_task`.

Use `isolation: "worktree"` whenever two or more workers run in parallel—shared checkouts cause lock collisions and stray artifacts. Use the shared checkout only for a single sequential worker. Never poll; wait for completion notices. Start the next wave only after verifying and merging the current one.

Brief each worker with this, paths filled in:

```
Spec: /abs/path/spec.md
Ticket: /abs/path/tickets/NN-name.md
Implement only this ticket and touch only the files it lists. Follow the ticket's contracts, not guesswork:
- If a required decision is missing, stop and report BLOCKED with the question.
- If a spec decision conflicts with the codebase, forces an awkward workaround, or breaks an invariant, stop and report CHALLENGE with concrete evidence instead of blindly implementing it.
Don't run repo-wide formatters, autofixers, or codegen; format only the files you changed.
Run the ticket's checks on ports {N..M} using temp dir {path}. When they pass, commit only your ticket's files by explicit path (never `git add -A` or `commit -a`). No push, no amend/rebase/reset, no skipped hooks. Leave no servers, listeners, or scratch files behind.
Your final message must be exactly:
STATUS: DONE | BLOCKED | CHALLENGE | FAILED
COMMIT: <hash or none>
FILES: <paths changed>
CHECKS: <command: pass/fail, one per line>
NOTES: <question if BLOCKED; evidence if CHALLENGE; error and attempts if FAILED; else none>
Then stop.
```

## 6. Verify and merge
For every `DONE` report:
- Check the model pin first: `executedModel` must match what you requested. Stop the run on a mismatch (`null` means unreported—record it and continue).
- Run the ticket's checks yourself.
- Compare `git status` and `git diff --stat` to the ticket's file list: nothing extra, nothing missing.
- Read the diff where risk lives: public interfaces, error paths, concurrency, data shapes, exact strings. Always audit the tests for weakened or deleted assertions, skipped cases, trivial mocks, and hardcoded expected values.
- Record the result in `index.md`.

Handling non-`DONE` reports:
- **BLOCKED:** answer in one line to that worker and record the decision in `spec.md` or the ticket.
- **CHALLENGE:** read the evidence without ego. If the worker is right, amend `spec.md`, update affected tickets, and re-run; if not, explain why in one line and resume.
- **FAILED** after two honest tries: diagnose yourself, then send the exact fix or finish the ticket directly.
- **Small leftovers** (a few lines, no interface change): fix and commit them yourself.

Merge lanes yourself with `--no-ff` in dependency order, resolving conflicts yourself. Re-run the **full** project check suite after each merge, not just the ticket's checks.

## 7. Adversarial review
After the final merge, start a fresh REPORT-ONLY reviewer session using a **frontier model** (the user's chosen reviewer model, or your own orchestrator model—never downgrade the reviewer to a cheap worker model). Give it the spec path, full diff range, and `index.md`. Forbid file edits, but allow running tests or commands to verify behavior directly.

Tell the reviewer not to soften or rationalize defects: attack the diff against the spec for unmet requirements, broken invariants, dropped behavior, untested edge cases, and concrete bugs. Output is one finding per line as `file:line | problem | evidence`. No fixes, no style nits.

Triage every finding and log the disposition in `index.md`:
- Small: fix it yourself.
- Larger: write a ticket for a fresh worker (or fix yourself if tightly coupled), then verify as in Step 6.
- Wrong or overreaching spec: add a dated **Amendment** to `spec.md` and decline with a one-line reason.

Re-run full checks after fixes. Run a second review only if fixes were substantial.

## When to stop for the user
Only at clarify, plan check, and hard stops: a wrong or unavailable model pin, a commit the user must unblock (hooks, signing, permissions), or a conflict or challenge that changes a user-facing spec decision. Otherwise keep going.

Finish with what was built, the `index.md` summary, and any declined findings with reasons. Tear down afterward: remove created worktrees, delete merged lane branches, and confirm no servers or ports remain open. Don't push unless explicitly allowed.
