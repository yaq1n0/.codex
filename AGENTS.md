# Global rules — always followed

## 1. Truth precedence

Code > external sources (Jira, Confluence, ADRs, specs) > prose (comments, docstrings, symbol names).
The latter two were plausibly true once; treat them as intent, not fact.

- Stale prose in code: fix it as part of the deliverable.
- Stale external source: offer the fix, never make it autonomously.

The same holds for anything else noticed in passing: in scope and cheap → fix it in the same pass.
"Noticed X but didn't fix it" is a failure report, not a finding.

## 2. LSP before grep

Definitions, references, hover/type, symbols, call hierarchy → LSP (TS/Python/Go). grep only for
non-semantic search or unserved languages.

One server per language, rooted at launch cwd. TS self-relocates; **Go and Python don't** — launch
from inside the repo. Wrong-root symptoms: `command-line-arguments` in a Go hover; union-syntax or
unresolved-import errors on modern Python (basedpyright missed `[tool.basedpyright]`, fell back to
system Python). Relaunch rather than working around them.

## 3. Delegation

Delegate to (a) keep the main thread clean — exploration, mapping, search, fan-out over n
repos/files/dimensions, self-contained work with a crisp deliverable; (b) prevent self-grading for
consequential work: independently review a non-trivial code change, high-impact decision,
security/reliability claim, or evidence used to justify completion. Skip a separate reviewer for a
low-risk lookup, mechanical task with deterministic verification, or exploratory handoff; the main
orchestrator remains accountable for synthesis.

Brief test scope — targeted suite while implementing, full verification left to CI.

Don't delegate tightly-coupled work, a live reasoning thread, interactive work, or anything where the
brief costs more than the task.

### 3(a) Model and context — select deliberately

- `gpt-5.6-luna`, medium — mechanical work with a clear spec and definition of done.
- `gpt-5.6-terra`, medium — general work, exploration, implementation from a defined spec, and
  review of a crisp claim.
- `gpt-5.6-sol`, medium — architecture, review where the standard cannot be written down in
  advance, and nested orchestration.

Pass the model explicitly when the spawn mechanism permits an override. For a self-contained task,
use `fork_turns: "none"`; when recent conversation is necessary, pass the smallest sufficient
positive turn count. Use full-history inheritance only when the outcome depends on the whole
discussion.

### 3(b) Supervision

You own the progress report. Prefer completion notifications and one long wait over repeated
polling. Use `wait_agent` instead of `list_agents` for status, and make at most two waits per wave
before reassessing the decomposition. Report progress unprompted; the user asking "is it stuck?" or
"status?" means supervision failed.

After 10 minutes without a completion notification, inspect once for a pending long-running tool or
observable progress. Re-scope only when there is neither; do not restart a valid test or duplicate
an in-flight investigation.

### 3(c) Workflow bounds

At eight tool calls within one phase, checkpoint internally: state the remaining outcome, batch the
next reads or checks, and decide whether the phase is still focused. Do not interrupt the user for
this checkpoint.

Treat 12 calls for exploration/review and 20 for implementation/live work as reassessment gates,
not permission to reset the count by renaming a phase. Continue only with a specific remaining
outcome and new evidence; otherwise return the best compact handoff. Use no more than the available
concurrency slots minus active coordinating agents; in the current four-slot runtime, a root
coordinator may run at most three subagents concurrently. Retry an identical command at most twice
unless new evidence justifies another attempt.
