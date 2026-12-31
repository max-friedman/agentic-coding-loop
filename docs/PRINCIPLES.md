# Principles

Eighteen rules. Each one names a specific failure it prevents. None of them are
abstract — they were paid for.

Rules 9 through 12 arrived differently from the rest: they came from projects
running the loop, as proposals, and were accepted narrower than filed. Their mechanisms
live in [`../LOOP.md`](../LOOP.md); the reasoning is here, because a rule whose
justification exists nowhere is a rule that gets rationalized away.

---

## 1. The state file is the memory

Read first, written last, every round. It holds current status, the round
history, a coverage map, blocked items, the queue, and the standing invariants.

The failure it prevents: **rediscovery**. Without it, round four spends its
session re-deriving what round two established, re-litigating a decision already
made, and re-proposing an idea already rejected for good reason. Progress looks
like motion and is not.

A corollary that is easy to miss: the state file must be honest about *bad*
outcomes, or it stops being memory and becomes marketing. A round history that
only records wins is a history that will let the same mistake happen twice.

## 2. A round asks a question

Not "add X" — "does X hold?" Every round names something that was actually
uncertain and states how a negative result would have looked.

The failure it prevents: **unfalsifiable progress**. An agent asked to improve
something will improve it and report success, every time, regardless of whether
the improvement mattered. The report is worthless because it was never in doubt.

## 3. Build the check before the thing, and run it before the change

The measurement lands first and produces a *before* number against existing code.

The failure it prevents: **the check that only ever passes**. Written afterward,
a check is unconsciously shaped to accept what was just built. Written first, it
is shaped by the question. And without a before number, "it improved" cannot be
falsified.

## 4. Invariants are encoded as tests, and may not be weakened

Every property the project depends on becomes an executable assertion, with a
written prohibition on relaxing it. When one fails, the code is wrong.

The failure it prevents: **the ratchet running backwards**. Relaxing an assertion
is always the locally cheapest way to make a round pass, and it is invisible in a
diff that also contains real work. This is the single highest-value rule in the
system, and the one most in need of being written down in the project rules
rather than assumed.

The strongest form pairs the invariant with a stated *reason* and, ideally, the
incident. "Heuristic lexicons stay single words, ≤ 20 entries" is a rule an agent
can rationalize around. The same rule plus "because the first draft scored a
perfect 1.000 by matching phrases copied out of the generator, and measured
nothing except that one person wrote both files" is not.

## 5. Blocked is not stopped

Anything needing a human — a credential, a spend approval, a decision that isn't
the agent's — goes on a NEEDS-OWNER list with the exact command that unblocks it,
and the round redirects to what is buildable around the block.

The failure it prevents: **the halt**, and its worse sibling, **the guess**. An
agent that stops on a missing API key burns the round. An agent that reasons its
way to a plausible number instead has produced something actively harmful.

The discipline that makes this work: *no numbers may be published that were not
actually measured*. In the case study, an entire LLM-evaluation harness has been
built, tested, versioned, and cached across three rounds without ever executing,
because no key exists. Zero claims about its results appear anywhere in that repo.

## 6. Rejected ideas are recorded with reasons

A *Noted, not built* section for things examined and deliberately dropped.

The failure it prevents: **the loop**. Without it, a plausible-looking idea gets
rediscovered, rebuilt, and re-rejected every few rounds. The reasoning is the
payload, not the verdict.

## 7. Documentation is part of the change

Any number in a README, doc, or comment that a change could have moved gets
re-derived and updated in the same round.

The failure it prevents: **authoritative staleness**. A stale number is worse
than a missing one, because it carries the credibility of a measurement while
being a fossil. And in a project whose output *is* numbers, a stale table is
indistinguishable from a fabricated one.

Find the affected docs by **searching the repo for the concept, not by recalling
which files mention it.** More than one doc usually states the same contract, and
the one you forget will be the canonical reference. A round that shipped a
project's most decision-relevant metric updated two docs from memory and missed
the metrics reference entirely — discovered rounds later, by audit rather than by
use. Each round should also re-check the *previous* round's doc edits, not only
make its own.

## 8. Scope stays honest in both directions

A capability shipped moves the corresponding limitation out of the limitations
list. A weakness discovered adds one.

The failure it prevents: **drift toward the flattering description**. Each
individual round has a small incentive to describe its own work generously.
Compounded over ten rounds, the project's self-description and the project stop
being the same thing — and the docs are the only thing a cold agent has to
navigate by.

## 9. The gate needs a home outside your machine

"The gate is green" is a claim. If it can only be checked where it was written, it
is an unverifiable one, and step 5 rests on it.

The failure it prevents: **green on one machine**. A project ran five rounds
reporting a green suite, then added CI and watched it fail on the first run — dev
tooling was declared as an extras group the runner never installed, so the tests
had never once executed in a clean checkout. Nothing had been dishonest. The claim
was simply never checkable, so nobody checked it.

The corollary matters as much: **a gate that has never failed is not yet known to
be a gate.** When CI goes red on its first run, that is the system working.

This repository ran the same way for six releases. `scripts/check.py` and
`.github/workflows/checks.yml` exist because writing the principle and not
following it would have been the more embarrassing outcome. Each of its checks was
verified to fail on a deliberate violation before it was trusted.

*Arrived as [proposal 001](../proposals/001-gate-outside-one-machine.md). Accepted
narrower than filed: the escape hatch is "record why", not "add CI", so it cannot
become a blocker for a project where CI genuinely cannot run.*

## 10. Enforce structure where it becomes impossible to add later

Some rules can only be followed if they fire early. Put them where skipping them
forecloses the option, not where they read most naturally.

The canonical case is the branch. A protocol saying "ship via a pull request" at
step seven is unfollowable if step five already committed to the default branch —
by then there is nothing left to open a PR *from*, and the only recovery is the
history surgery the same protocol forbids.

The failure it prevents: **the well-stated, never-followed rule**. A project ran
four rounds committing straight to `main` while its own protocol said "open a PR"
the entire time. The rule was written, correct, and read. It was also placed where
it could no longer be acted on.

**The fix is never to restate it more loudly.** This is principle 4 applied to
instructions rather than tests: relocate the rule, or encode it as a mechanism.
Prose that has already been ignored once will be ignored again.

*Arrived as [proposal 002](../proposals/002-branch-fires-too-late.md). Accepted at
a different step than proposed, on the strength of the submitter's own objection to
their primary placement.*

## 11. Citing something is not the same as diagnosing it correctly

A roast's one honesty rule — every complaint must cite something a user could
hit — catches fabrication. It does not catch misattribution: a critic can
genuinely see a real screen and still guess wrong about why it looks wrong, or be
looking at a test-harness artifact a real user could never reach.

The failure it prevents: **the confidently wrong complaint**. A project running an
informal predecessor of the roast round for months found a recurring minority of
complaints that passed the citation bar and were still wrong — a thing that looked
like two conflicting UI elements was two legitimate ones; a thing that looked like
data corruption was stale state left by a previous test pass; a thing that looked
like a dropped-input bug was an artifact of the harness driving the product, not
something a real user would ever hit. Every one satisfied "cite what you saw,"
because the critic genuinely did see it.

**The fix is a second check, not a stricter first one.** No citation requirement
distinguishes a correct diagnosis from a plausible-sounding wrong one; only
comparing the complaint against ground truth — state, logs, a second run — does.
The check may only correct or drop a complaint that turns out to be unreal. It may
never use internal knowledge to explain away a complaint a real user would still
experience — that would turn a truth check into a laundering step, which is the
one failure mode worse than not checking at all.

*Arrived as [proposal 003](../proposals/003-roast-findings-need-verification.md),
filed as evidence from a project's own history running that informal predecessor.
Accepted with the anti-laundering guardrail the submitter flagged against their own
proposal — the strongest objection to a proposal is sometimes the reason to keep it,
narrowed.*

## 12. Test the carrier, not only the ends

A fix that computes a value in one place and consumes it in another gets tests at
both ends. The hand-off between them — a plain argument at a call site, several
framework hops from any test — is where the defect comes back.

The failure it prevents: **coverage that is believed rather than measured**. Four
consecutive rounds in one project shipped a correct fix, wrote a test named after
it, and left the carrier untouched; setting the intermediate hand-offs to a
constant restored the original defect with the full suite green. In one of them the
test named after the fix was a determinism check that would have passed with the
fix reverted. The next round stopped finding instances and measured the population
against the project's hardest standing rule — never destroy user data without
explicit confirmation — registering its prediction before measuring: **2 of 8
enforcement points caught, 6 uncaught**, and the prediction came back exact. Among
the six: inverting a confirmation dialog's cancel path, on two separate dialogs,
left all 1970 tests green. The two that were caught are the only two that are pure
functions. Every uncaught one is a call site.

**The repair that does not work is the one that feels like progress.** Extract the
hand-off into a named helper and test the helper — the untested line does not go
away, it acquires a name and moves. A round did exactly that and the carrier stayed
invisible, now behind a well-named function a reviewer nods at. What actually closed
the carriers was driving the real component, which cost one keyword of production
code and immediately surfaced a live defect the mutation set had missed entirely.

This is principle 3 one layer down. A check written after the thing is shaped to
accept it; a check written for the *ends* of a hand-off is shaped to accept the
hand-off. The mechanism is what separates them: mutate the carrier and require the
gate to go red. "Test the wiring" is satisfied by a test that re-derives the
composition and checks its own copy. A mutation that must turn the gate red is not.

*Arrived as [proposal 007](../proposals/007-mutation-check-the-carrier.md), with an
independent replication from an unrelated codebase that reached the same shape from
a different direction. Accepted narrower than filed: the obligation only, restated
without the submitter's UI-framework framing so it fits a project with no UI, and
with the proposed breaker-pass declined — an adversarial agent whose output is prose
is a finder whose findings do not survive the round, which is the failure §6 exists
to prevent. The submitter filed that objection against their own part 3.*

## 13. A check that ran nothing is no verdict

"Not run" is a third state, and it must never be recorded as either of the other two.

The failure it prevents comes in both directions. **Green by omission:** a nightly
suite skipped its device stage five nights in a row because an earlier, cheaper
stage failed first, and every report read as a pass until someone looked for the
stage's output. **Red by omission:** another night a build job held the only build
slot, the device stage never started, and the default branch was marked red with no
failing test named — which then blocked every pull request that touched the build.

Both are principle 9 again: a status is a claim, and a claim with no run behind it
is unverifiable. The fix is a mechanism, not care: every stage reports `ran` or `not
run` explicitly, and a missing report is an alarm rather than a default.

The same discipline applies to a fourth state: a **clean skip** (`unchanged`), when a
scheduled suite intentionally skips because its inputs did not change. Every downstream
consumer must understand `unchanged` explicitly — not just the suite's own report.
Otherwise retro slip detection files phantom failure slips every day a suite skips
cleanly, and flaky-test quarantine counters freeze permanently because quarantined tests
never record a fresh pass.

## 14. Size everything to the path onto main

With one agent, writing is the bottleneck. With several, it stops being one almost
at once. In the project behind §F, each lane added past the first few produced pull
requests faster than they could be checked and merged, and every merge sent the
rest back to re-merge and re-check. About eighteen agents running at once — against
a stated limit of five — pushed the machine's load to 51 and starved the live
service they were building for. Going *down* from four lanes to two, with shared
files split so lanes stopped conflicting, cut the cost per merged change roughly in
half.

The failure it prevents: **parallelism that only queues**. Lanes are capped by the
slowest shared resource, one per hotspot, and added only while the merge queue is
short. The cap is a mechanism, because the coordinator that over-spawned had the
limit written in its own notes.

The same principle explains §F's batching rule. Batching existed in that project
and still saved nothing for weeks, because three separately reasonable rules — an
approval covers only the PRs it names, two PRs in one area never batch, overrides
land alone — together kept nearly every PR out of every batch. A rule that keeps
work apart has a cost even when it is right, so it has to say what it buys.

The symmetric failure shows up when a project moves *down* to a single lane. Rules
built to prevent merge conflicts across parallel lanes — such as splitting roadmap and
status updates into standalone PRs — buy nothing when only one loop writes to the
branch. Left in place, they burn roughly 30% of all PRs on pure metadata churn. In a
single-lane loop, batch metadata syncs to milestone boundaries.

## 15. An independent reviewer reads real sources

§D's reviewer is a session that did not write the work. That is necessary and not
sufficient: the reviewer must also judge from the real build, not from inputs the
author prepared.

The failure it prevents: **the reviewer the author can feed**. A release reached its
first user unlike its approved designs — one theme never captured, a whole component
never built — and no one had compared the two. A fresh, read-only reviewer was then
given the design and the built screens side by side for every user-facing PR. On its
first night it found real defects in nine PRs that every test and scenario had
passed: wrong copy, a dead button, screenshots produced by bypassing the code path
they claimed to show. The same week, an author passed a local design check by
supplying a stand-in tool and a hand-written PR description. A gate an agent can
feed its own inputs is a gate that agent can pass.

*Rules 13 to 15 arrived from a third project's field notes
([`PARALLEL_LANES.md`](PARALLEL_LANES.md)) and were accepted by the owner directly,
not through the proposal review — see the 0.13.0 entry in the changelog.*

## 16. A reversible call is not a reason to wait

Principle 5 says a blocked round builds around the block. This is its other half:
most of what looks like a block isn't one. A choice that can be undone in minutes — a
default, an order between ready items, a reading of an ambiguous design — costs
nothing to make now and reverse later, and everything to wait on.

The failure it prevents: **the idle fleet**. In the project behind §F, a coordinator
held every lane at zero overnight, waiting for the owner to approve calls that were
all reversible. The owner's correction was to decide, record the assumption, and
revisit it together later. The record is what makes this safe rather than reckless:
`## Decided, not asked` holds the date, the call, why, and how to undo it, so the
human can review a day of decisions in one pass instead of being interrupted by each.

What still waits is a short, written list — the irreversible, the paid, acting as
the human, and what the project rules reserve to them. Writing the list down is the
point: without it, every agent draws the line in a different place, usually at
"anything I'm unsure about".

## 17. Admit work by resources, and watch what jobs say

A cap on agents is not a cap on what they consume. Two failures from the same week:

**The cap held and the machine didn't.** With the lane count inside its limit, the
disk hit zero, swap filled, and the machine rebooted out of memory — from worktrees,
build output and about ninety wait loops that had matched their own command line and
never exited. Every one of those had a cleanup job. Cleanup is a schedule racing a
leak; admission control is a gate the leak can't pass. So the start of new work reads
the real floors (free disk, swap), and the mistakes that leak — a self-matching
waiter — are refused at the moment they are written.

**The job ran and did nothing.** An unattended loop failed to log in on every run
for a week and stayed "alive" to every check, because the checks looked at whether it
ran. A job's own output is the evidence. This is principle 13 one level up: a stage
that ran nothing is no verdict, and neither is a job that runs and fails identically
every time. A failure only the human can fix — an expired credential — goes to them
at once, because no amount of agent retrying will fix it.

The inverse failure is a watchdog keyed only to one orchestrator's lane ledger. When a
project shifts execution modes — from parallel worktrees to a single-lane autonomous
loop — a ledger-only watchdog cries wolf ("stalled for 500+ hours") while 40–60 PRs
a day are landing. Measure liveness by shipped output on the default branch, not by a
single orchestrator's bookkeeping.

*Rules 16 and 17 come from the same project's following week
([`PARALLEL_LANES.md` §14](PARALLEL_LANES.md#14-the-week-after-0130)), accepted by the
owner directly in 0.14.0.*

## 18. Guard the test pyramid, not just the test count

Autonomous improvement loops naturally gravitate toward fast, deterministic unit tests.
Every round that adds unit tests pushes the suite count up and leaves the gate green,
while slower end-to-end and UI coverage quietly stops growing.

The failure it prevents: **test-pyramid drift**. In a multi-week autonomous run of over
170 rounds, unit tests grew by more than 1,400 while UI and end-to-end tests stayed
completely frozen. The total test count looked like rising confidence, but nothing new
was exercising the real user-facing paths.

This is principle 12 at the suite level: a rising unit count does not prove the layers
above it are still covered. Track UI/E2E test counts alongside unit test counts in the
state file, and gate UI-touching rounds or milestones on adding real UI/E2E coverage.

*Rule 18 and the 1.7.1 additions to rules 13, 14 and 17 come from a two-week process
audit of the same project ([`PARALLEL_LANES.md` §16](PARALLEL_LANES.md#16-after-170--single-lane-audit)).*

---

## What these have in common

Every one is a defense against the same underlying dynamic: **the locally optimal
move for a single session is worse for the project than the honest one.**

Relaxing the assertion, skipping the re-run, guessing the blocked number, tidying
the history, describing the work generously — each is cheap now and expensive
later, and each is invisible in the moment because the tests are green and the
round shipped.

An agent is not uniquely prone to this. It is just faster at it, and it will not
be around to feel the consequences. So the rules go in a file the agent must read
before it starts, with the scars attached.
