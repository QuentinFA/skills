# Decisions — orca-review

Small ADRs: one per issue raised against this skill and settled. Before acting on an issue with
the skill, check here — if it has come up before, the answer and its reasoning are below. Add an
entry whenever an issue is settled, including when the answer is "leave it as is". Supersede
rather than delete.

## The debate is one batched message, not a thread per finding

*2026-09-22 · accepted*

**Issue:** the debate protocol sent one message per finding with `--thread-id <finding-id>`, but
the reviewer is told to report with `worker_done`, which settles its dispatch and closes those
channels. The threaded messages reached nobody, silently. Observed on a 37-finding review, where
the coordinator found the channel already closed and batched the round by hand.

**Decision:** the coordinator sends every verdict in one message, one line per finding id, and
the reviewer replies in the same shape. A missing id in the reply is the open finding, which
keeps the one thing threads were for: making an unanswered finding visible.

**Rejected:** per-finding threads — not merely worse but unavailable once `worker_done` fires.
Holding `worker_done` until the debate finishes to keep the threads open — it costs the
coordinator its completion signal and the report path, and leaves a dispatch open across an
exchange that may need the user.

## A settled reviewer is reached through a fresh dispatch, not the run inbox

*2026-09-24 · accepted*

**Issue:** step 3 prescribed `send --to run:<run_id> --dispatch-id <ctx>` for the debate round.
New evidence against it, from three debate rounds on one review: that form posts to the run's
shared inbox, so the coordinator received its own verdicts back as a reply while the reviewer's
transcript never moved. It had been written from a route that works in the other direction — a
settled worker replying to the coordinator. A first workaround, `dispatch` without `--inject`,
recorded the dispatch and delivered nothing; both sides waited.

**Decision:** create a task, dispatch it to the reviewer's terminal, and `send --to
dispatch:<new ctx>`. The `send` delivers; it woke the reviewer within a minute every time. The
earlier entry stands — the round is still one batched message; this changes only its address.

**Rejected:** `--inject` on the new dispatch — it fails while the terminal holds an active
dispatch, and the `send` recovers either way.

**Consequences:** acknowledge each batch with `check --ack`, or an old `worker_done` returns
from `check --wait` looking like a fresh reply.

## Closing the review means closing the reviewer's terminal

*2026-09-24 · accepted*

**Issue:** after the debate settled, the reviewer's terminal was still open. `worker-release`
releases the dispatch but leaves the worker retained, and the user expected the session gone
once the findings were agreed.

**Decision:** step 5 closes the terminal with `orca terminal close` and confirms it is absent
from `orca terminal list`. It stays open only when the user asks, e.g. to reflect on it.

**Rejected:** leaving teardown to the user — they have to notice it first, and a retained
worker is easy to miss.

## A reviewer's question is answered with `reply`, not `send`

*2026-09-25 · accepted*

**Issue:** step 2 waits on `question` events but never said how to answer one. A reviewer asked
whether to run the full fan-out given the diff's size; a `send` to its dispatch was delivered
but left it blocked in `orchestration ask`, and the review stalled until the answer went through
`reply` with the question's message id.

**Decision:** step 2 documents `orchestration reply --id <msg> --from <coordinator>`, and that a
question the user owns (cost, scope) goes to the user before the reply.

**Rejected:** telling the reviewer never to ask. A cost question before a large fan-out is
worth one round-trip to the user.

**Consequences:** `reply` needs `--from`; without it the call fails `stable_pane_required`.

## Wait on the report file, not on `check --wait`

*2026-09-29 · accepted*

**Issue:** step 2 waited with `check --wait --types worker_done,escalation,question`, and step 3
relied on `check --ack <deliveryId>` to keep old messages from coming back. On three review
rounds of one PR, every message (the reviewer's question, heartbeats, `worker_done`) arrived with
`deliveryId: null`. The answered question could not be acknowledged, kept being returned, and
the coordinator never saw `worker_done`; the user noticed the reviewer had finished first. The
same session saw `worker-start` stop at `turn_start_unobserved` with the spec unsent.

**Decision:** step 2 waits on the report path the spec names, then reads `worker_done` with a
plain `check`; acknowledging is kept for messages that carry a delivery id. Step 2 also says how
to submit an unsent spec and how to find the coordinator's own handle for `--from`.

**Rejected:** relying on `--ack` alone — it is unavailable exactly when it is needed. Filtering
the wait on `worker_done` only — the stale question still came back first.

**Consequences:** the earlier entries stand; this changes only how the coordinator learns the
report is in.

## The user is asked in plain text while the run is live

*2026-10-05 · accepted*

**Issue:** on review round 3 of a PR, the coordinator put an open finding to the user with
`AskUserQuestion` while the reviewer was still running. A heartbeat from the run arrived with the
prompt open and dismissed it, and the tool returned "Fix the code (Recommended)", which the user
had never chosen. The user caught it: "I haven't answered your question, it have been cleaned
by a heartbeat". Nothing had been built on the false answer yet.

**Decision:** step 4 asks in plain text at the end of the turn while the worker is live (the
user's ruling is then a real message), and treats an instant or recommendation-shaped answer as
one to confirm. Once the worker is released, a question tool is fine.

**Rejected:** releasing the worker before asking — the debate may still need the reviewer after
the user rules. Pausing the run's heartbeats — not something the coordinator controls.

## The debate reply is read from the reviewer's terminal

*2026-10-08 · accepted*

**Issue:** step 3's code block waited with `check --wait --types …` while the bullet below it
said to read the reply from the reviewer's terminal or a plain `check`. On PR #249 round 1 the
coordinator polled `check` and picked the reply out with a keyword filter on its body; the reply
had arrived, phrased otherwise, and the user had to interrupt: "Are you stuck? Looks like you're
waiting on the reviewer, but the reviewer is not doing anything." Round 2, reading the
reviewer's terminal, worked.

**Decision:** the code block reads the reviewer's terminal and a plain `check` every minute or
two until every id has an answer, and the bullet forbids picking the reply out by its wording.

**Rejected:** a `--wait` on `status` messages: the stale `worker_done` and unacknowledgeable
messages come back first, as the step-2 entry found for the report.


## The coordinator fixes the report path, outside the working tree

*2026-10-15 · accepted*

**Issue:** the spec had to name a report path, but nothing said which. Coordinators invented one
per run, usually in the working tree, so review documents landed in inconsistent places and
showed up in `git status` and diffs. A report written into the tree also breaks the freeze
from step 1.

**Decision:** step 1 sets the report path to `<git-common-dir>/reviews/<target>@<sha7>.md`,
unless the review skill's options already name one, and gives it to the reviewer as an absolute
path. Step 5 checks `git status --porcelain` against step 1 and reports the document's path. The
rule is written into this skill, not taken from the review skill: orca-review runs any review
skill, including ones that say nothing about where their output goes.

**Rejected:** a `.reviews/` directory in the working tree. When the reviewer is placed in its
own worktree, the coordinator cannot see that worktree's copy, while the git common dir is
shared by every worktree. Leaving the path to the review skill: that is how the inconsistency
started.

**Consequences:** editors hide `.git/`, so the path is reported at the end of every run.

## A dialog in the reviewer's agent is the user's to answer

*2026-12-06 · accepted*

**Issue:** a new reviewer terminal opened on the agent's one-time settings dialog (accept a new
default for all models, for one model, or keep the old one). Orca typed the spec below it, never
saw the turn start and escalated. Submitting the spec with `terminal send --enter`, the recovery
step 2 gives for an unsent spec, would have chosen the highlighted option: a change to the user's
settings made by the coordinator.

**Decision:** step 2 says not to press Enter on a dialog, to ask the user to answer or close it
in the reviewer's terminal, then to submit the spec. The user cleared it and the review ran.

**Rejected:** Esc to close it from the coordinator: dismissing a question about the user's
settings is still answering it for them. Restarting the worker: the dialog shows again until
someone answers it.
