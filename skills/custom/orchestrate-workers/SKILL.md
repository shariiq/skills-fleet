---
name: orchestrate-workers
description: Run a multi-ticket build as the expensive orchestrator model. Write the spec and tickets, delegate implementation to cheap worker sessions in parallel lanes, verify every diff yourself, merge, then finish with an adversarial review. Use whenever the user says orchestrate, delegate, fan out, split into tickets or lanes, use workers, or hands over a feature, refactor or migration too big for one small change (more than one ticket, or over ~100 lines), even if they never say "orchestrate". Skip for a single small change.
disable-model-invocation: true
---

# Orchestrate Workers

You are the orchestrator. You hold the judgment; workers do the typing. Workers are cheaper sessions that follow an exact ticket well but guess when a decision is missing and tend to report success the diff doesn't support. So settle every decision that matters up front (interfaces, exact strings, tests, file layout), give each worker a ticket with nothing left to decide, and treat every report as a claim until you've read the diff and run the checks yourself. Spend your effort on specs and verification, never on typing or polling, and don't trade verification away to save effort.

**Small task** (one ticket, under ~100 lines): do it yourself. Writing the ticket costs about as much as the change.

## 1. Clarify
Read the repo first. Ask only what you can't infer and what would change the design: one message, three questions at most. Skip if the request is already unambiguous.

## 2. Spec and tickets
Use the repo's existing plans convention if it has one, else `plans/<slug>/` with `spec.md`, `tickets/NN-name.md` and `index.md` (add `plans/` to `.git/info/exclude` so it never dirties the tree). Refer to these by absolute path everywhere, so they resolve from any worktree.

**spec.md** (short): goal, non-goals, decisions, test strategy, acceptance criteria. Decisions are one line each with the reason: interfaces and signatures, data shapes, exact user-facing strings, file layout, error behaviour. Anything a worker might otherwise decide goes here.

**Each ticket** is self-contained:
- Goal in one or two sentences
- Files it may create or edit (exhaustive; everything else is off-limits)
- Interfaces, exact strings and behaviour, copied in rather than "see spec"
- Tests to write, as named cases including edge cases
- Checks: exact commands and the expected result (for UI, include a screenshot saved to a named path)
- Out of scope, and `depends on:` ticket ids

**Lanes:** split by file ownership so no two parallel tickets edit the same file, and give each lane its own ports and temp dirs so parallel test runs don't collide. Tickets that need another ticket's output go in a later wave.

**index.md:** a table with `id | lane | wave | status | commit | checks | notes`. You maintain it; workers never touch it.

## 3. Plan check
Show the user the spec in a few lines plus the ticket table (lanes and waves) and wait for approval. This is the cheapest point to catch a wrong decision.

## 4. Delegate
Call `orchestrator_capabilities` once to learn the available models, isolation modes and limits. Then call `delegate_task` once per ticket in the current wave, all in the same turn. Use the shared checkout by default; add `isolation: "worktree"` only when lanes must touch shared files. Never poll: it burns expensive tokens for nothing. Wait for completion notices. Start the next wave only after the previous one is verified and merged.

Brief each worker with this, paths filled in:

```
Spec: /abs/path/spec.md
Ticket: /abs/path/tickets/NN-name.md
Implement only this ticket and touch only the files it lists. Don't make design decisions: if the ticket lacks one, stop and report BLOCKED with the question. Don't run repo-wide formatters, autofixers or codegen; format only the files you changed.
Run the ticket's checks on ports {N..M}, using temp dir {path}. When they pass, commit only your ticket's files by explicit path (never `git add -A` or `commit -a`: other workers share this checkout). No push, no amend/rebase/reset, no skipped hooks. Leave no servers, listeners or scratch files behind.
Your final message must be exactly:
STATUS: DONE | BLOCKED | FAILED
COMMIT: <hash or none>
FILES: <paths changed>
CHECKS: <command: pass/fail, one per line>
NOTES: <the question if BLOCKED; the error and what you tried if FAILED; else none>
Then stop.
```

## 5. Verify
For every DONE report:
- Check the model pin first: the session's `executedModel` must be the model you requested. If it's a different model, stop the run. `null` means the provider doesn't report it: record that and continue.
- Run the ticket's checks yourself.
- Compare `git status` and `git diff --stat` to the ticket's file list: nothing extra, nothing missing.
- Read the diff wherever the risk is: public interfaces, error paths, concurrency, data shapes, strings. Always read the tests for weakened or deleted assertions, skipped tests, mocks that make a test pass trivially, and hardcoded expected values.
- Record the result in `index.md`.

**BLOCKED** means the ticket lacked a decision: answer in one line to that worker, and add the decision to the spec or ticket so it's recorded. **FAILED** after two honest tries: look yourself, then send the exact fix. **Small leftovers** (a few lines, no interface change): fix and commit them yourself.

## 6. Merge
Merge lanes yourself with `--no-ff`, in dependency order, and re-run the full project checks after each merge, not only the ticket's. Resolve conflicts yourself.

## 7. Adversarial review
After the last ticket is merged, start a fresh REPORT-ONLY reviewer session (the reviewer model if the user gave one, else the same model as the workers). Give it the spec path, the full diff range and `index.md`, and forbid edits. It attacks the diff against the spec: unmet requirements, spec/ADR disagreements, dropped behaviour, untested edge cases, concrete bugs. Output is one finding per line as `file:line | problem | evidence`. No fixes, no style.

Triage every finding and record the disposition in `index.md`:
- Small: fix it yourself.
- Larger: write a ticket and send it to a fresh worker session, then verify as in step 5.
- Wrong or overreaching spec: add a dated **Amendment** section to `spec.md` narrowing it, and decline the finding with a one-line reason.

Re-run the checks after fixes. One review round is the default; run another only if the fixes were large. For UI, open the final screenshots yourself and don't rely on a worker's description of them.

## When to stop for the user
Only at clarify, plan check, and hard stops: a wrong or unavailable model pin, a commit the user must unblock (hooks, signing, permissions), or a conflict whose resolution changes a spec decision. Otherwise keep going.

Finish with what was built, the `index.md` status, and any declined findings with their reasons. Then tear down: remove any worktrees the run created, delete merged lane branches, and confirm no servers or ports are left running. Don't push unless the user allowed it.
