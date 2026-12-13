# Decisions — reflect

Small ADRs: one per issue raised against this skill and settled. Before acting on an issue with
the skill, check here — if it has come up before, the answer and its reasoning are below. Add an
entry whenever an issue is settled, including when the answer is "leave it as is". Supersede
rather than delete.

## Bundled files are referenced relative to the skill directory

*2026-09-21 · accepted*

**Issue:** `SKILL.md` told the subagent to read `~/.claude/skills/reflect/reflect-agent.md`, a
path that only exists under the symlink install.

**Decision:** pass `reflect-agent.md` as an absolute path resolved from the skill's own
directory.

**Rejected:** keeping the hardcoded path — under a plugin or skills.sh install the subagent would
be handed a path that doesn't exist. Same issue as the matching entry in `commit`.

## Routing comes before extracting, and memory is one home among several

*2026-09-22 · accepted*

**Issue:** a reflection pass over a 37-finding review filed two skill *defects* as `reference`
memories — a wrong instruction in `review-angles`' shared contract, and a self-contradiction in
`orca-review`'s debate protocol. As memory they help only if a future session happens to recall
them, while the skills stay broken for every run. Worse, once the skills were fixed the memories
turned false, and would send a future session to fix what is already fixed. The user had to ask
"no improvement to the skills?" to surface it.

**Decision:** the agent decides *where* each learning belongs — commonly a skill, a repo decision
record, the repo itself, or memory — before it applies the memory bars. Non-memory learnings are
reported under `BELONGS ELSEWHERE`; the agent never touches the repo itself. The listed homes are
not a closed set: when none fits, the agent names one and says why.

**Rejected:** memory as the only destination, which is what produced the mis-filing. A closed
set of homes — it force-fits into memory, the one home that accepts anything; in the same
session an SSRF-guard verification that belonged in a repo test landed under
`OFFERED, NOT SAVED`, where it read as declined. Letting the agent fix the skill itself — it is
spawned cold and read-only on the repo by design, and a cold agent editing a skill it has only
just met is a worse trade than one extra hop through the parent.

## Skill proposals come from operations, not from candidates

*2026-09-22 · accepted*

**Issue:** a session can work out a repeatable multi-step operation that no skill covers, and
reflection had no route for it other than memory.

**Decision:** the agent may propose **at most one** skill per pass, and never creates it. The bar
mirrors an angle's in `review-angles`: ran end-to-end, steps derived rather than recalled, and a
real cost to getting it wrong. `SKILL.md` asks the parent to name the operations it had to work
out for itself.

**Rejected:** inferring operations from the transcript alone — the agent sees steps being
performed but cannot tell improvisation from a skill being followed; only the parent knows.
Proposing freely — a skill proposed from one convenient occurrence is the over-saving failure the
memory bars exist to prevent, one level up. The default is none.

**Consequences:** tested on the session that prompted this entry, the rule proposed nothing and
routed its best candidate into `commit` as an addition rather than a new skill.

## Mods are a routing home and a kind of proposal

*2026-10-08 · accepted*

**Issue:** Claude Code mods — plugins of function hooks that draw panes, bands and status lines,
and block or rewrite tool calls — run on events with no model in the loop. Reflection had no
route for them. A learning of the form "this should run without the model" could only land
under "a hook or settings entry", a defect in a mod the user owns had no row, and the one
proposal a pass may make could only be a skill. Yet the clearest mod candidates are mechanical
work a session does by hand turn after turn: polling for a file, re-checking branch and PR
state, enforcing a rule by remembering it.

**Decision:** a mod is a routing home with its own row, and its `DECISIONS.md` is read before
routing to it, as a skill's is. The single proposal may be a skill or a mod: a mod when the
work is mechanical, a skill when each step needs judgment, and both halves of one proposal when
an operation has both. The parent's seed brief names mechanical work it did by hand and the mods
involved in the session.

**Rejected:** a separate quota for mod proposals — it doubles the surface for the over-proposing
this skill guards against. Folding mods into "a hook or settings entry" — a settings hook is a
shell command with no state or drawing, while a mod has its own code, tests and decision record,
so a defect in one has to be routed to it by name. Inferring mechanical work from the transcript
alone — for the same reason as operations: polling and re-checking look like ordinary tool calls.

**Consequences:** not yet exercised on a real reflection pass.

## Repos carry their own checks in `.claude/reflect.md`

*2026-12-13 · accepted*

**Issue:** a repo can set up a working process (hooks that guard live systems, a state file to
keep current, a research-then-propose loop) and the user wants each session checked against it.
The generic pass has no way to know what that repo expects, and this repo is public, so the
checks can't live in the skill.

**Decision:** an optional `.claude/reflect.md` at the repo's top level lists the checks. The
agent answers each one (held, broke with the evidence, or not exercised) under a `REPO CHECKS`
section, and routes whatever broke like any other learning. A missing file never blocks the
pass: the agent proposes checks drawn from the session, and the parent asks the user whether to
create the file. If the user says the repo doesn't need any, the parent creates the file saying
so, so the question isn't asked again.

**Rejected:** making the file required, which would stop the pass in every repo that predates
it. Asking only when the file is missing, without writing anything when the user declines:
the same question would come back at the end of every session. Letting the agent create the
file: it stays read-only on the repo, as decided above, so the parent writes it on the user's
answer.

**Consequences:** the parent now writes one file in the repo, and only on the user's answer. A
check the session never reached is reported *not exercised*, never *held*, so a clean report
isn't mistaken for a verified one.
