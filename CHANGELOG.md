# Changelog

How a change reaches a project depends on how it consumes the loop. Plugin installs
follow the `version` in `.claude-plugin/marketplace.json`, so they get a change when
it is released. Projects that fetch `LOOP.md` from `main` — the path `docs/ADOPTING.md`
lists first, and the one the scheduled-round templates use — get it on their next
round after the merge. Every release gets an entry here; it records what changed, it
does not hold it back.

Versioning is [semantic](https://semver.org): MAJOR for a change to the protocol
that existing state files or rounds must adapt to (1.0 renamed `NEEDS-MAX` to `NEEDS-OWNER`), MINOR for new capability, PATCH
for wording and fixes.

## [1.7.1] — 2026-12-31

Four lessons from a two-week process audit after shifting from parallel worktrees to a single-lane autonomous loop.
Docs and protocol guidance only; no hook or schema changes, so existing state files need nothing.

**Added**
- `docs/PRINCIPLES.md`: Principle 18 (*Guard the test pyramid, not just the test count*) — track UI/E2E test counts
  alongside unit test counts and gate UI-touching rounds or milestones on real UI/E2E coverage. Extended Principles 13
  (propagate clean skips `unchanged` to downstream consumers), 14 (don't apply multi-lane metadata sync splits to a
  single-lane loop), and 17 (measure watchdog liveness by shipped output, not one orchestrator's lane ledger).
- `LOOP.md`: §5 step 6 and `Test-pyramid drift` anti-pattern; §F *Roles* note on batching metadata syncs to milestone
  boundaries in single-lane loops; §F *Red default branch* clean-skip propagation; §F *Watching and the human* watchdog
  liveness from shipped output.
- `docs/PARALLEL_LANES.md` §16: field notes for the four single-lane audit lessons and their mapping table row.

## [1.7.0] — 2026-11-23

Cloud-first spawns and a budget for the build slot, fail-fast PR body checks and batch prelanding, and disk that stays
above the floor by itself. Everything new is opt-in or inert until configured, except two kit defaults noted below; no
protocol change, so existing state files need nothing.

**Added**
- `spawn_gate.py`: `spawn_gate.require_local_need` (cloud first): a local writing Agent spawn must carry a line of its
  own `Needs: local (<why>)`, else it is refused with `spawn_gate.cloud_hint`. Exempt: read-only prompts and types, forks,
  `isolation: remote`, and a spawn from a cloud session (`spawn_gate.local_exempt_env`, default `CLAUDE_CODE_REMOTE`).
- `admission_gate.py`, `lane_ledger.py`: `lanes.max_build_helpers` (build-slot budget): a spawn that declares
  `Needs: local` without `no build` is refused while that many running lanes already use the build slot (new `build`
  flag in the ledger, shown by `lane_ledger.py list`). And `lanes.override_file`: an owner-approved, expiring raise of one
  lane kind's cap, up to `lanes.override_ceiling`; missing, unreadable or expired means the normal cap.
- `watchdog.py`: `watchdog.cleanup_command` runs itself once per low-disk episode when free disk is under
  `watchdog.auto_cleanup_gb` (15), and `disk_low` opens only if the disk is still under its floor afterwards; a run made
  above the floor is followed by one more if the disk then falls under it.
- Kit `scripts/prelanding.py`: fail-fast body checks before any worktree or check (a gate change without its review
  line, a review line that names the author, an unreadable `Intentional revert:` line), `--body-only [--pr N] [--body FILE]`,
  and `--batch PR...` (one run for several PRs, a pass per head, red bisected by halves; gates, `alone_paths` and
  conflicting PRs run alone; `--plan`, `--json`).
- Kit `scripts/throwaway_worktrees.py`: at most `prelanding.max_throwaways` (2) scratch worktrees at once, removed on
  SIGTERM and SIGHUP too, and a sweep of stale ones. Kit `worktree_gc.py`: `worktree_gc.recreatable_prefixes` removes a
  waiting work item's detached, clean worktree after ten idle minutes.
- Kit docs: landing (fail fast, disk, batch prelanding, a bigger merge train, the helper's worktree goes at the merge),
  helper rules (`Needs: local`, `--body-only` first), PLAYBOOK (cloud first). `docs/PARALLEL_LANES.md` §15: the week's
  lessons, including two rules for a project's feedback loop (a fix approves itself and a screen change goes to the owner
  as a before/after; the owner's own feedback builds before automated feedback).

**Changed**
- Kit prelanding now runs the body checks before it makes its worktree, and puts the worktree under `.loop/throwaways/`
  of the main checkout instead of the system temp dir. A configured `prelanding.checks` is unchanged.
- The merge-train size in `docs/PARALLEL_LANES.md` is six, not four (one culprit in six costs about five extra runs).

## [1.6.0] — 2026-11-20

A paused release pipeline that alerts, a cutover gate that checks the build users run, reviews an auto-queue can't
skip, and a stalled coordinator the watchdog can see. No protocol change, so existing state files need nothing. The
release checks are off until the `release` knobs are set, but two changes are **on by default**: `lanes_idle` now
fires (and wakes the coordinator) on 0 lanes for 30 minutes even with no ready row, and kit prelanding treats a PR
whose body has a `Cutover:` line (`cutover.when_body`, `^\W*Cutover:`) as a cutover, refusing it (exit 14) until
`cutover.passes_file` records a recent whole-suite pass. Set `cutover.when_body` to `""` to turn that off.

**Added**
- `watchdog.py`: `release_paused` (the cause and the resume command, coordinator only), `release_stuck` after
  `release.stuck_hours` (the human at once), and `build_stale` (the build users run lacks shipped changes over
  `release.stale_days` old), from the new `release` knobs; off while unset. `lanes_idle` now fires on 0 lanes whether
  or not the ready list shows ready work, and says `COORDINATOR STALLED` when the coordinator's last turn
  (`.loop/coordinator_stop.json`, now written on every turn end, opt-in or not, and read only for the registered
  session since its registration) is as old: a heartbeat its wait script touches can't tell.
- `coordinator_digest.py`: a `Release:` line (running or paused, the build users run and its age). The lane count
  stays from the ledger only.
- Kit `scripts/cutover_gate.py`, run by prelanding (exit 14): a cutover (`Cutover:` in the body, or `cutover.when_paths`)
  is refused while the pipeline is paused, when a config cutover would switch on code the published build lacks, and
  without a whole-suite pass in 24 h on a commit containing its base. An ordered cutover checklist in the kit's
  landing doc.
- Kit prelanding: `prelanding.review_lines` requires an independent reviewer's line (`Fidelity: OK (<reviewer>, ...)`)
  for PRs that declare or touch what it lists (exit 13); `missing_review_lines()` lets an auto-queue skip them.
- Kit `scripts/review_land.py <PR> --line "..."`: the PR's exact branch (reusing, fast-forwarding or refusing local
  copies), main merged in, the review line written through a per-PR body file, prelanding, then `review_land.after`
  (`scripts/land.sh {pr}` or your queue).
- §F: reviews can't be bypassed by queueing; a cutover checks the shipped build; a paused release pipeline must alert;
  detect a stalled coordinator from its turns. The kit PLAYBOOK: one quiet watch per session (a pid-lock recipe for the project's own wait script).

**Fixed**
- `coordinator_stop.py` saved the turn end only with `coordinator.require_checks` on, so nothing could see a stalled
  coordinator by default.
- Kit prelanding read `.loop/config.json` from its scratch worktree, where the git-ignored file never is, so
  configured checks and knobs were ignored; it reads the main checkout's now.

## [1.5.0] — 2026-11-20

Rules that say why, a named list of what needs no approval, and a land queue that can hold a PR. Kit docs and §F
only; no protocol change, so existing state files need nothing.

**Added**
- The kit's PLAYBOOK splits the hard rules into **Safety** (only the owner waives one) and **Mechanics** (hook- or
  script-enforced), each with its reason, and names what the coordinator does without approval. The helper rules give
  every rule its reason, name the routine work a helper does without a go-ahead, and gain "Finishing work" and
  "Communicating clearly", adapted from Anthropic's
  [prompting guide for Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2).
- §F: name what needs no approval; Safety vs Mechanics with reasons; a PR kept out on purpose is held, not dropped.
  The kit's landing doc adds the queue's held state (`hold <PR> --why`, `add --unhold`, holds in `status`, skipped by
  any auto-queue). `hooks/README.md` states the contract a hook's block message follows: what it blocked, why, and
  what to do instead (no hook code changed).
- A lesson in `docs/PARALLEL_LANES.md`: route a crashing test process's crash log into the build directory and have the
  check print the crashing frame.

## [1.4.0] — 2026-11-20

Gates that can't be skipped, cleanup that finds what it missed, and a coordinator that doesn't wait. New capability
in the kit and new rules in §F; no protocol change, so existing state files need nothing.

**Added**
- Two hooks. `wip_limit.py` blocks `gh pr create` while too many open PRs change product code
  (`wip_limit.max_open_prs`, 7; drafts and reverts pass). `coordinator_digest.py` puts a few lines of facts in front
  of every coordinator turn: running lanes against the floor, the heartbeat and the watchdog's flags, and how many
  decisions in the assumptions log the owner hasn't reviewed.
- `git_rules.py` blocks a skipped gate: `git commit --no-verify` / `-n`, `git push --no-verify`, and a landing
  script's override flag from anyone but the coordinator. It blocks a helper's `git worktree add` outside the managed
  dirs (`git_rules.worktree_dirs`) and warns on a command prefixed with a gate-changing environment variable.
- `gh_rules.py` warns when a PR body comes from a shared scratch file instead of a per-PR one.
- Opt-in "finish before starting" in `admission_gate.py`: no new feature lane while more than
  `finish_before_start.max_waiting_prs` PRs wait to land; bug and process lanes still start.
- `scripts/prelanding.py` refuses a branch that changes a gate together with product code unless an independent
  reviewer is named (`Gate change: reviewed by ...`; on once `prelanding.code_paths` is set), and a stale merge that
  undoes lines main gained since the branch forked (new `scripts/stale_revert.py`).
- `scripts/worktree_gc.py` removes finished, clean, idle worktrees wherever they live, and
  `scripts/waiter_reaper.py` kills orphaned Claude Code waiter shells. Schedule both next to the watchdog.
- The watchdog flags `lanes_idle` (no lanes while ready work waits) and `rule_drift` (a private rule note newer
  than the written rules), and writes `.loop/watchdog_flags.json` for the digest.
- The kit ships `docs/process/assumptions-log.md`. §F, the kit's PLAYBOOK, helper rules and landing doc gain the rules
  behind all this: never skip a gate, a gate change is its own PR, never wait on the human for a reversible call, one
  number per limit, rules live in the docs, per-PR scratch files, worktrees only in managed dirs, a WIP limit, and a
  check that picks where tests run fails closed.

**Changed**
- `waiter_guard.py` finds `pgrep` inside `$(...)` and past options that take a value (a `-u <user>` before `-f`).
- The coordinator's default watch is a quiet background task with a check-in every two hours, not an event Monitor
  every 30 minutes: idle wake-ups re-read the whole context. `coordinator_stop.py` and `session_reminder.py` say so.
- `bootstrap_kit.py` copies no test files from the kit's `scripts/` either; the gate runs them here.

## [1.3.1] — 2026-11-19

**Fixed**
- The kit's `scripts/prelanding.py` no longer passes when nothing ran. Since 1.3.0 stopped copying hook tests into a
  project, its default ran zero checks and recorded a pass. It now reads `prelanding.checks` from `.loop/config.json`
  (or `PRELANDING_CHECKS`) and fails when neither lists a check. The kit's `CLAUDE.md` and `landing.md` say so.
- `.gitignore` ignores `__pycache__/`, so running `scripts/check.py` leaves a clean tree.

## [1.3.0] — 2026-11-19

Makes the installer safe on a real repository. Behaviour change in the kit, no protocol change.

**Changed**
- `bootstrap_kit.py` merges into an existing `.claude/settings.json` (adds missing env keys, matchers and hooks; never
  drops or reorders yours; keeps `settings.json.bak-<time>`) and stops with a loud message, changing nothing, when it
  can't merge safely. It never overwrites `CLAUDE.md`: an existing one gets `CLAUDE.loop.md`, or with `--force` a marked
  section. `--force` no longer rewrites `.loop/config.json`. New `--dry-run`.
- It no longer copies `test_*.py` into the project; `--test` runs them from this repo's `hooks/`.
- Two opinionated hooks are now off until `.loop/config.json` turns them on: `gh_rules.block_pr_merge` (the `gh pr
  merge` block) and `coordinator.require_checks` (the coordinator Stop hook). `admission_gate` stays on; the README and
  `hooks/README.md` say its default disk floor (15 GB, `resources.min_free_disk_gb`) and how to change it.
- README: a five-minute first path (gap brief, `docs/STARTER.md`, the kit with `--dry-run`) before the long docs, now
  under "Deep dive"; the 16 hooks are the private project's count, 10 ship here; an
  invitation to a first outside user.

**Added**
- `scripts/test_bootstrap_kit.py`, run by the gate: merge, dry-run, no tests copied, an unmergeable settings file,
  `CLAUDE.md`.

## [1.2.0] — 2026-11-19

Fixes the 1.1.0 kit: the lane cap could never trip, the gates blocked every spawn out
of the box, two copies of each hook disagreed, and the kit still named the source
project's scripts and notes. No protocol change.

**Added**
- `hooks/lane_ledger.py`, the ledger writer `admission_gate.py` said was "not shown".
  PostToolUse on Agent/Task records a spawned lane in `.loop/lanes.json`, SubagentStop
  removes it, and an entry older than `lanes.stale_hours` counts as ended. Tests
  drive both hooks end to end and see the cap trip, then free a slot.
- `.loop/config.json`, the knobs file (`hooks/_loop.py` holds the defaults;
  `hooks/README.md` documents each knob). `bootstrap_kit.py` writes it.
- `scripts/check.py` runs every `hooks/test_*.py` where it lives, fails if the
  template grows its own copy of a hook, and fails on source-project references in
  the kit (its scripts, state paths, plan names, private notes, `TODO`s).

**Changed**
- A spawn prompt without a `Lane:` line counts as the default kind (`feature`) with
  a warning, instead of being blocked; `lanes.require_lane_line` restores the block.
- `spawn_gate.py`'s model, rules and no-notify checks are opt-in
  (`spawn_gate.require_*`), and the rules wording is configurable.
- The disk floor (15 GB) and swap ceiling (6 GB) come from the config; on a smaller
  machine the defaults scale down (`resources.scale_to_machine`). A value you set is
  used as given.
- One copy of each hook: `hooks/`. `bootstrap_kit.py` installs every file there into
  `.claude/hooks/`; `templates/project-kit/.claude/hooks/` and
  `hooks/settings.example.json` are gone (the kit's `settings.json` is the one
  wiring). The stash rule is the kit's: a bare stash, `pop`, `clear`, or an
  `apply`/`drop` naming no entry is blocked; a tagged `git stash push -m <tag>` is
  allowed. The docs now say the same.
- `master_session.py` / `master_stop.py` became `coordinator_session.py` /
  `coordinator_stop.py`: their state lives in `.loop/`, and the watcher and check-in
  they look for are config patterns, not the source project's scripts.
- `live_checkout.py` guards nothing until `LOOP_LIVE_CHECKOUT` is set (it defaulted
  to a made-up path).
- README: the kit is "a starter version of the landing pattern", not "what that
  project uses today"; the flow diagram marks which steps the kit ships.

**Removed**
- `lander_clones.py`: it guards clones the starter `land.sh` never makes.

## [1.1.0] — 2026-11-19

A new project can install the working environment the loop runs in, not only the
state file. No protocol change.

**Added**
- `templates/project-kit/` and `scripts/bootstrap_kit.py`: hooks and their
  `settings.json`, a `CLAUDE.md` skeleton with a hard-rules section, process doc stubs
  (playbook, helper rules, landing), generic `prelanding.py` and `land.sh`, the
  watchdog and the state file. It never overwrites a file; `--test` runs the hook
  tests in the new repository.
- Most of the kit is harvested from the project that runs the loop (its own
  `loop_harvest.py`), scrubbed of that project's details; `docs/harvest.json` records
  what was harvested, so drift says which side changed.
- The `loop-init` skill installs the kit before §B when asked for the whole
  environment.
- `scripts/check.py` installs the kit into an empty repository and runs its hook
  tests, and checks its `settings.json` wires every hook.

**Fixed**
- `scripts/check.py` read every entry under `templates/` as a file; it now skips
  folders.

## [1.0.1] — 2026-11-19

Fixes three places that contradicted the rest of the repo. No protocol change.

**Fixed**
- `.claude/CLAUDE.md` still gave the old cause for the silent Routines ("no
  repository attached") and said each prompt now attaches the repository. It now
  gives #37's established cause — the fired sessions had no ToolSearch and no MCP
  tools — and points at the pause.
- This repo's state file named the plugin as 0.10.0, four releases late. It names
  1.0.1, and its live sections say "the owner" instead of a first name. Past round
  entries are unchanged.
- The README now says its headline numbers come from the private app project and
  that only the process and six generic hooks are published, and it adds one outcome
  row, cost per merged change, with its caveat.

**Added**
- `scripts/check.py` fails when the state file's plugin versions disagree with
  `marketplace.json`. Seen failing before the fix: it reported the state file's
  1.0.1 against the manifest's 1.0.0.

## [1.0.0] — 2026-11-19

The protocol's list of things only a human can unblock was named after one person.
It is now `NEEDS-OWNER`. That changes a heading every adopting project's state file
has, so this is a MAJOR release. Nothing else in the protocol changes.

**Migration (one step).** In your `docs/plans/LOOP_STATE.md`, rename the heading
`## NEEDS-MAX` to `## NEEDS-OWNER`, and update references to it in the current
sections. Leave past round entries as they are: rounds are never edited.

```bash
sed -i.bak 's/^## NEEDS-MAX$/## NEEDS-OWNER/' docs/plans/LOOP_STATE.md
```

Skip it and a 1.0.0 round will look for `## NEEDS-OWNER`, not find it, and may add a
second, empty list beside the old one.

**Changed**
- `NEEDS-MAX` → `NEEDS-OWNER` in `LOOP.md`, the skills, the templates, the docs and
  the example state file. Past round entries and earlier changelog entries keep the
  old name.
- `README.md` cut to about a hundred lines: what this is, the three product gaps for
  the Claude Code team, outcomes, one diagram, three ideas with their reasons, who it
  is for, status, and links. A CI badge and a "last round" line. The round example,
  the team mapping, the measurement plan and the full gap list moved to
  `docs/WALKTHROUGH.md`, `docs/ON_A_TEAM.md` and `docs/FOR_CLAUDE_CODE_TEAM.md`.
- The skill table lives only in `docs/ADOPTING.md`; `scripts/check.py` checks it
  there and checks that the README links it.
- `.claude/CLAUDE.md`, `CONTRIBUTING.md` and this repo's state file say plainly that
  rounds and the Routines are paused.

**Added**
- `docs/STARTER.md`: the 20% version, a state file and three hooks.
- `docs/ON_A_TEAM.md`: how the roles map to a team, what to measure to know this
  works for someone else, and a plan for a first outside user.
- `proposals/rejected/012`, and fuller dispositions for 004–011, from the bookkeeping
  PR #38, which had waited since September.

**Fixed**
- The README said the round Routine failed for lack of an attached repository and
  that the 24-hour self-merge was running. Issue #37 established that its sessions
  had no MCP tools at all, and the self-merge has not run since September. Both
  claims now match.
- Proposal issues #2, #3 and #14 were still labelled `needs-triage` after they were
  accepted and released. They are labelled `accepted`.

**Why 0.13.0 and 0.14.0 skipped the proposal review.** The proposal path exists for
findings from downstream projects, filed as public issues with evidence anyone can
check. Those two releases came from the owner's own private app project. Its logs
can't be published in full, so a proposal citing them couldn't be checked by the
reviewer the way the rubric requires. The owner accepted them directly and the
changelog says so in each entry. That is weaker evidence than the rubric's, and it is
labelled as such: if a later proposal or audit contradicts any of it, that evidence
wins. The scheduled reviewer has also had no proposal to judge since September.

**Blast radius**
- Every adopting project renames one heading. No round step, rule or stop condition
  changes.

## [0.14.0] — 2026-11-18

The week after 0.13.0, the project behind §F ran its rules under a release push and
failed in four new ways: the machine ran out of disk and memory with the lane cap
respected, an unattended job failed silently for a week on an expired login, the
coordinator idled every lane waiting on reversible calls, and a pre-check stopped at
the first refusal. This release carries what generalized, plus one untested shape
(goal loops).

**Approved by the owner directly**, like 0.13.0, from that project's logs
([`docs/PARALLEL_LANES.md`](docs/PARALLEL_LANES.md) §14). No reviewer agent judged
it against the rubric.

**Added**
- **Hard rule: a reversible call is not a block.** Decide, act, log it in
  `## Decided, not asked`; only the irreversible, the paid, acting as the human, or
  what the project reserves to them goes to NEEDS-MAX.
- **Hard rule: never stub, wrap or feed a gate to get past it.** Run every other
  check and report them with the refusal.
- **§F *Sizing* 5–6:** admission control (the start mechanism also refuses below a
  disk or memory floor); a waiter never matches itself (hook-refused, with a reaper
  for old ones).
- **§F *Watching*:** the watchdog reads each unattended job's own output; a failure
  only the human can fix reaches them at once.
- **§F *Goal loops* (opt-in):** one long-running lane aimed at a single PASS/FAIL/NOT
  RUN command, scoped to what keeps it red, with a kill budget written at the start.
  **Unproven**: the first one was parked within hours.
- **§F stop conditions:** a resource floor breached; a goal loop over budget.
- **§F:** lane prompts point at `## Standing invariants`; a lane may self-review with
  a fresh agent, advisory only; the hand-back pre-check runs on the final head,
  PR description included.
- **Principles 16–17:** a reversible call is not a reason to wait; admit work by
  resources, and watch what jobs say.
- **`hooks/`:** six generic, tested Claude Code hooks (admission gate with lane cap,
  hotspots, disk and swap floors; bare `git stash` and merge-chain block; pattern-kill
  block; self-matching waiter guard; live-checkout edit block), an outside watchdog,
  and `settings.example.json`. `scripts/check.py` now runs their tests.
- **`docs/PARALLEL_LANES.md` §14**, the week's field notes.

**Changed**
- `## Decided, not asked` lines now carry *why*, and the template says the list is
  never waited on.
- `README.md` rewritten around the multi-agent project: what it is, scale, the flow,
  the key ideas, one round end to end, product gaps for the Claude Code team, how it
  maps to a team, and what would show it works for someone else.
- `docs/PARALLEL_LANES.md` leads with its top ten lessons; the full notes are an
  appendix.
- `.claude/CLAUDE.md` says "the owner" instead of a name.

**Fixed**
- Stale claims about the proposal record. Fourteen proposals have been judged: five
  accepted, nine rejected. The six rejected ones that had files still said
  `proposed`; they now say `rejected`, carry their verdict, and live in
  `proposals/rejected/`, as `proposals/README.md` always said they would.

**Blast radius**
- **No correct single-agent usage changes** beyond the two hard rules, which name
  behaviour the existing rules already implied ("blocked is not stopped"; "never
  relax an assertion"). §F additions apply only with `lanes` above 1. No state-file
  section is added or renamed, which is why this is MINOR.

## [0.13.0] — 2026-11-12

The protocol assumed one agent. A third project ran one coordinator and up to five
agent lanes in parallel for seven weeks, and almost everything it paid for was
about getting work onto main, not about writing it. This release carries the parts
that generalize.

**Approved by the owner directly**, not through the proposal pipeline in
`CONTRIBUTING.md`. The evidence is one project's own logs, recorded in
[`docs/PARALLEL_LANES.md`](docs/PARALLEL_LANES.md); no reviewer agent judged it
against the rubric. If a later proposal or audit contradicts any of it, that
evidence wins.

**Added**
- **`LOOP.md` §F — Parallel lanes**, opt-in through a new human-set `lanes` setting
  (default 1; §0 step 7 points at it). One coordinator reviews and merges every lane's
  PR and owns the state file's shared sections; lanes never merge and never edit
  them. A cap enforced by a mechanism, one open PR or lane per hotspot, lanes sized
  to the slowest shared resource and to a short merge queue. One merge path with a
  pre-check on the branch merged with main, a queue instead of hand-written waiters,
  batching by default with bisection, no stacked PRs, a stale-merge refusal. A red
  default branch holds only what it could affect, known reds don't block, a red
  counts after one retry, environment failures are held rather than bounced. Quiet
  watching, an outside watchdog, resource floors. Three extra stop conditions.
- **Two hard rules.** *A check that ran nothing is no verdict* — record `not run`,
  never green or red. *Remove what you created* — worktrees, temp directories,
  processes, explicitly and by PID.
- **§B step 6a.** Bootstrap queues a mechanism (a gate check or a pre-tool hook) for
  every project rule that must hold with zero exceptions; fail closed for the
  irreversible.
- **§D: hand off at a budget, not at the limit.** Long sequences and chains keep their
  state in a file from the first step and end at a round boundary well before the
  context is full.
- **§D review check: what a user sees matches its spec**, compared state by state
  from the real build, never from inputs the author supplied.
- **`## Decided, not asked`** in the state file: calls made on the human's behalf,
  one line each with how to reverse it, read and cleared by the human. **`## Lanes`**
  for §F. Both in the template.
- **The `loop-lanes` skill**, the coordinator's entry point to §F.
- **Templates:** `PROJECT_RULES.template.md` gains a table of rules enforced as
  mechanisms.
- **Principles 13–15**: no verdict from nothing run; size everything to the path onto
  main; an independent reviewer reads real sources.
- **`scripts/check.py` derives two lists instead of trusting them**: every skill must
  appear in the README and ADOPTING tables, and every `## ` section in §6's table must
  exist in the state-file template. Each was seen failing before it passed — the
  skill check on this release's own new skill, the template check by deleting a
  heading.

**Changed**
- §D's limit of two open round PRs applies per lane when §F is on.
- README: a third data point, honestly scoped; "two projects, one author" is now
  three.

**Why**
- In that project about eighteen agents once ran against a stated limit of five
  and starved the service under development; a written limit did not stop it, a hook
  did. Going from four lanes to two, with shared files split, roughly halved the
  cost per merged change. Batching existed for weeks and saved nothing because three
  separately reasonable rules kept PRs out of every batch. Fourteen scheduled suites
  in a row came back red and about 2 of ~15 fixes written for them were real bugs; one
  night's "red" had no failing test at all, because the stage never started. An
  independent read-only reviewer comparing designs with built screens found real
  defects in nine PRs on its first night that every test had passed.

**Blast radius**
- **No correct single-agent usage changes.** `lanes` defaults to 1 and §F does not
  apply. Existing state files lack `## Decided, not asked` and `## Lanes`; add them
  empty (or "single lane") at the next round — nothing breaks without them, which is
  why this is MINOR.
- The two new hard rules apply to every project. A round that recorded a skipped
  stage as green was already violating "a gate that has never failed is not yet known
  to be a gate"; this names the case.

## [0.12.0] — 2026-09-16

§D said a session may run three rounds, and said the reviewer must be a session that
did not write the work. Rounds 2 and 3 could not satisfy both.

**Added**
- **A stop condition:** *the only reviewer available is the round's author.* §0.4a
  needs a session that did not write the work; the sequence stops and the next firing
  reviews and merges. Without a named condition, a round that hit this had no halting
  state to report under §7 — and the path that kept the sequence moving was to merge
  its own work, which §D forbids two subsections away.

**Changed**
- **The round-budget row** now reads "Default 3 where review comes from outside the
  session, otherwise 1." It previously read "Default 3", which was permission for
  something §D separately forbids. This costs no lines and brings the general budget
  into line with what §D's *Unattended runs* section already required on its own.

**Why**
- A session ran one round, opened its PR, and found that continuing meant reviewing
  its own work — two rounds not run against a budget that said three were available.
  The contradiction replicated in a second project within an hour, one round *earlier*
  than first described: §0.4a fires at the start of the next round, so the first
  continuation is already blocked.
- The evidence is thin by round count and that is not the right measure here. This is
  a contradiction between three lines of `LOOP.md`, provable by reading rather than by
  running. More importantly the failure is **undetectable after the fact** — a
  self-reviewed merge looks exactly like a reviewed one in the history — so a low
  observed frequency is what this defect predicts even if every project has hit it.

**Blast radius**
- **No correct usage changes.** A project running rounds back-to-back with review from
  outside the session — a human, a separate session, a scheduled reviewer — keeps its
  budget of 3. A project running one round per firing, which is the scheduled default,
  already behaved this way.
- What changes is a project that was running rounds 2 and 3 with no reviewer but
  itself. That was already a violation of §D's independence rule; this makes it a
  visible stop instead of a silent fork. Nothing invalidates an existing
  `LOOP_STATE.md`, and no in-flight round has to adapt — hence MINOR rather than
  MAJOR, which turns on whether any *correct* usage must change. If a maintainer
  reads that call differently, this is the entry to revisit.

**Accepted as filed** ([proposal 009](proposals/009-session-budget-versus-fresh-reviewer.md), #29)
- Both parts landed; the wording is the protocol's, not the submitter's. The new row
  cites §0.4a rather than restating the independence rule it points at, and the budget
  row was edited in place rather than extended.

## [0.11.0] — 2026-09-16

§5 gains one step: a fix that carries a value from where it is computed to where
it is used must mutate the **carrier**, not only the ends.

**Added**
- **`LOOP.md` §5 step 5 — the carrier check.** Set each intermediate hand-off to a
  constant and confirm the gate goes red. Both ends of a hand-off can be tested and
  green while the wiring between them is unchecked, and extracting that wiring into
  a named helper relocates the untested line rather than testing it. Where nothing
  can drive the carrier, the round says so in the code beside it and may not let its
  writeup imply coverage the gate does not have.
- **Principle 12** in `docs/PRINCIPLES.md`, carrying the reasoning and the incident.

**Why**
- Four consecutive rounds in one project shipped a correct fix, wrote a test named
  after it, and left the carrier untouched — setting the hand-offs to a constant
  restored the original defect with the full suite green. In one, the test named
  after the fix was a determinism check that would have passed with the fix
  reverted. The next round pre-registered a prediction and measured the population
  against that project's hardest standing rule: **2 of 8 enforcement points caught,
  6 uncaught**, exactly as predicted. Among the six, inverting a confirmation
  dialog's cancel path on two separate dialogs left all 1970 tests green. The only
  two caught are the only two that are pure functions; every uncaught one is a call
  site. An unrelated codebase reported the same shape independently.
- This is principle 3 one layer down. A check written for the *ends* of a hand-off
  is shaped to accept the hand-off, the same way a check written after the thing is
  shaped to accept the thing. Requiring the gate to go red is what makes the
  difference mechanical rather than advisory.

**Cost, stated for the projects that never had the problem**
- One conditional step, read every round, that fires only when a round's fix carries
  a value across a hand-off. A project whose rounds do not do that reads six lines
  and acts on none of them. Nothing is invalidated: existing `LOOP_STATE.md` files,
  in-flight rounds, and every `§5.N` reference in an append-only round history stay
  correct, because the step was appended rather than inserted.

**Accepted narrower than filed** ([proposal 007](proposals/007-mutation-check-the-carrier.md), #23)
- The UI-framework framing is gone; the rule triggers on the shape of the hand-off,
  not on the boundary it crosses, so it applies to a project with no UI.
- The proposal's part 2 (*drive the real component — make it visible to tests*) was
  declined: it assumes a visibility keyword and a component-rendering harness. The
  half that generalises — that extracting into a named helper does not discharge the
  obligation — is in the rule.
- The proposal's part 3 (an adversarial *breaker pass*) was declined on the
  submitter's own objection: prose findings do not survive the round unless
  something converts them into queue items, and nothing specified that conversion.

## [0.10.0] — 2026-07-27

Optional domains: a project can layer project-shaped rules onto the core
protocol without the core protocol ever naming one.

**Added**
- **Domain discovery.** A Domains table in `llms.txt`, a domain-check step in §B
  Bootstrap (step 2) and §0 Preconditions (step 1), and a `**Layers:**` field in
  `templates/LOOP_STATE.template.md`. An agent adopting the loop reads one table
  and decides whether a domain fits — no plugin install required just to
  discover one, and no forcing a fit when none does.
- **`domains/ux-roast`** — the first domain, shipped as its own marketplace
  plugin (`loop-ux-roast`, versioned independently of `loop`), additive to core
  via a symlinked `LOOP.md` and its own `DOMAIN.md`: parallelized maker+checker
  fixes for disjoint findings, and a coverage map keyed by user-facing surface.
  Deliberately does not redefine roasting or verification — §E and its step 2
  already cover that generically as of 0.9.0; the domain only adds what's still
  genuinely project-shaped on top.

**Why**
- The review rubric's own posture (`docs/REVIEW_RUBRIC.md`, hard disqualifier 6)
  is that project-specific workflow belongs in a project's own rules, not a
  proposal to the shared protocol every project must read. A domain plugin is
  the mechanism for exactly that gap: rules real enough to be worth sharing, but
  shaped for one kind of project rather than every project running the loop.
  Nothing here is a proposal to LOOP.md's required steps; a project that never
  opts in behaves exactly as before.
- Explicitly excluded from the domain: an unattended auto-merge tier without a
  separate review session. §D's current MUST (0.7.0) is that a round never
  merges itself — that is a stop condition's cousin, not a project-specific
  workflow choice, and disqualifier 1 rejects weakening a MUST "as an escape
  hatch" even when the escape hatch is opt-in. A project that wants this stays
  on it as a documented local divergence, not a shared plugin setting.

**Blast radius**
- Zero for a project that never fetches a domain — llms.txt gains one table, and
  §B/§0 gain a check that resolves to "no match, proceed core-only" immediately
  for any project without a fitting domain.

## [0.9.0] — 2026-07-27

A roast can cite something real and still be wrong about it. Now it has to survive
a second check before it reaches the queue.

**Added**
- **§E step 2 — Verify against ground truth.** Every complaint that survives
  step 1's citation requirement is checked against application state, logs, or a
  second run, and tagged `real`, `critic-mistake`, or `environment-artifact`. Only
  `real` complaints shape the verdict (now step 3) or reach the queue.
- **`docs/PRINCIPLES.md` §11** — citing something is not the same as diagnosing it
  correctly, with the anti-laundering guardrail: ground truth may correct or drop
  an unreal complaint, never explain away one a real user would still hit.
- `templates/ROAST_LOG.template.md`'s complaint table gained a `verified` column.

**Why**
- §E's existing rule — every complaint must cite something a user could hit —
  catches fabrication. It does not catch misattribution: a critic can genuinely
  see a real screen and still guess wrong about why it looks wrong, or be looking
  at a test-harness artifact no real user could reach. [Proposal
  003](proposals/003-roast-findings-need-verification.md) evidenced a recurring
  pattern of exactly this across many rounds of one project's history, predating
  this repository's own §E.
- Verification is placed *before* the verdict, not after, so a complaint later
  found to be an environment-artifact never shapes what the roast claims a real
  user would experience.

**Blast radius**
- One additional step per roast, one additional table column. Near-zero cost for
  a roaster that already has ground-truth access while roasting; this is the step
  that catches the failure for a roaster deliberately kept blind to internals.

## [0.8.0] — 2026-07-28

An empty queue can now refill itself — **opt-in, and off by default**.

**Added**
- **§E Roast round.** When the queue empties and `roast-on-empty` is enabled, the
  loop meets the product as a first-time user with no goodwill, writes an unkind
  verdict, and turns the complaints that survive a falsifiability test into queue
  items. Ships no features; the deliverable is the critique.
- **`## Loop configuration`** in the state file — three human-set settings:
  `roast-on-empty`, `indefinite`, `roast-budget`. All default off. A round may
  never write this section, and §D's *never weaken your own limits* now names it
  explicitly.
- **`docs/plans/ROAST_LOG.md`** — an append-only changelog of roasts, with a
  template. Every roast deduplicates against it.
- **`loop-roast` skill**, and `loop-run` now consults the configuration when the
  queue empties.
- **A new stop condition:** a roast producing no complaint absent from the roast
  log ends the sequence regardless of `indefinite`.

**Why**
- The empty-queue stop is correct for most projects and stays the default. But it
  is also the condition a long-running project hits first, and the honest options
  at that point were "stop" or "invent work". §E is a third: generate work, but
  only from evidence a user could hit.
- Three mechanisms keep this from becoming the work-invention machine the
  empty-queue stop was written against. Every complaint must cite a command,
  page, or step a user could actually reach — a complaint supported only by the
  round history is struck. Only complaints that survive rephrasing as a
  falsifiable question reach the queue; the rest are recorded as *noted, not
  queued*. And a roast that finds nothing new stops the loop, so exhaustion is
  detectable rather than papered over.
- `indefinite` lifts **only** the empty-queue stop. A red gate, a would-be-weakened
  invariant, two consecutive blocked rounds, an uncommitted round, a twice-attempted
  item, a dirty tree, and a PR backlog above two all still halt the sequence.

**Fixed**
- **Orphaned round PRs no longer deadlock the loop.** The review step only ever
  looks at the *previous* round's pull request, so a PR left open by a
  request-changes verdict was never revisited — its fix landed on a separate
  branch as a separate round, and nothing connected the two. Each one permanently
  consumed a slot against the two-open-PR backlog rule, so two of them halted the
  sequence for good with no failing check to explain why. Review now closes
  superseded PRs, and a request-changes verdict records the PR number in the queue
  entry so the fix can be traced back to it. Applies to every project, not only
  those enabling §E — but it matters more under `indefinite`, where more firings
  means more request-changes verdicts.

**Blast radius**
- Zero for projects that do not opt in to §E. A state file with no `## Loop
  configuration` section behaves exactly as it did on 0.7.0 — the settings default
  off and the empty-queue stop fires as written. No existing state file needs to
  change. The PR fix above changes review behavior for everyone, in the direction
  of closing fewer sequences.

**Known limitation, stated rather than buried**
- A roast is a model's impression of a user, not a user. It finds broken
  quickstarts, unexplained errors, and undocumented assumptions. It does not find
  what users want, because it has never wanted anything. Roast-derived items are
  maintenance work with evidence behind them, not a roadmap.

## [0.7.0] — 2026-07-27

Rounds are now **reviewed** before they merge, not merely gated.

**Added**
- **§D *Reviewing the previous round*.** A round never merges itself; the next
  round's session reviews and merges it — a fresh session that did not write the
  work and cannot be attached to it. Six checks read the diff against the round's
  own claims: the finding is supported, a before-number exists, the change is one
  item, nothing was weakened, docs quoting moved numbers were updated, and the
  state file entry is honest.
- **Three outcomes, only one of which merges** — merge, request changes (comment,
  leave open, queue the fix), or close as wrong-headed with the reasoning recorded
  under *Noted, not built*.
- **§0 step 4a** — review the previous round before picking up the new item.

**Why**
- Merging was already autonomous, but its conditions were mechanical: green CI, no
  change-requests, no weakened invariant. Green CI proves the code runs, not that
  the round did what its writeup says. A PR whose finding the diff did not support,
  or that skipped the §3 before-number, would have merged.
- The asymmetry was the tell: proposals to change the *protocol* got a
  reject-by-default rubric and a real audit, while rounds changing *a project* got
  a checklist — and the checklist path is the one that runs several times a week.
- The independence needed for this already existed and was going unused: round
  N's PR is merged by round N+1's session.

**Constraint**
- The reviewing session must **not fix the PR itself.** Repairing it collapses
  reviewer and author into one agent and destroys the only independent check in the
  sequence. Comment, leave it, queue the fix as a round with its own before/after.

## [0.6.1] — 2026-07-27

**Changed**
- `templates/PROJECT_ROUTINE.md` now states that a project running the loop must
  not depend on this repository to function, and shows how to stay that way.

  The upstream watchdog had briefly been extended to check a downstream project's
  pull requests. That was backwards coupling: it would grow a hardcoded branch per
  adopting project, make every project depend on infrastructure it does not
  control, and put one repository in the position of knowing about all the others.
  The state file is project memory, not global memory, and the same applies to
  everything around it. Upstream now ships the protocol and this page — no central
  scheduler, no shared watchdog, no list of adopting projects.

- **Merging folds into the round rather than into a second Routine.** The previous
  round's PR is merged at the start of the next one. The gap between firings is
  then the veto window with no timer to configure, and the same step can notice
  when rounds are being produced faster than they are reviewed.

- **Liveness checks file issues, not notifications.** A push notification is
  ephemeral — miss it and the finding is gone, with no state and nothing to close
  when fixed. An issue persists, dedupes if it searches before filing, and closes
  when the failure clears. It must also distinguish *broken* from *legitimately
  idle*: an empty queue is a correct stop, and the response is pausing the Routine,
  not repairing it.

## [0.6.0] — 2026-07-27

This repository starts following its own rules. 0.4.0 shipped "the gate needs a
home outside your machine" while having no gate; every check had been run by hand,
in one environment, by the agent that wrote the code.

**Added**
- **`scripts/check.py`** — the gate. Stdlib only, runs identically on a laptop and
  in CI. Validates the manifest, every skill's frontmatter, that each skill inlines
  `LOOP.md` rather than restating it, that all relative links resolve, and that no
  instruction file loads `proposals/`.
- **Version-bump enforcement.** A change to `LOOP.md`, `skills/`, or `templates/`
  without a version bump now fails CI. This was a checkbox in the PR template —
  prose where a mechanism was available, which the rubric rejects.
- **`.github/workflows/checks.yml`** — runs the gate on every push and PR.
- **`LOOP.md` §4: mechanical churn gets its own commit.** Formatting sweeps and
  regenerated files go in a separate, explicitly behavior-free commit. Mixed into
  logic changes they make the diff unreviewable and poison `git blame` for every
  line they touch.
- **`LOOP.md` §5.4: search for the concept, do not recall which files mention it.**
  A round shipped a project's most decision-relevant metric, updated two docs from
  memory, and missed the canonical reference — found rounds later by audit.
- **Principles 9 and 10** — the reasoning behind the rules proposals 001 and 002
  put into `LOOP.md`. Both were merged in 0.4.0 with their mechanisms recorded and
  their justifications nowhere, which is how a rule gets rationalized away later.

**Verified**
- Every check was confirmed to *fail* on a deliberate violation before being
  trusted: a behavior change without a bump, a broken link, a skill that stopped
  inlining the protocol, and an instruction file loading `proposals/`. Two of the
  four first attempts were flawed test harnesses rather than passing checks, and
  were redone. A gate that has never failed is not yet known to be a gate.

**Note**
- Principles 9 and 10 came from downstream proposals; principle 11 as filed was
  declined, since "never publish a number you did not measure" already exists in
  principle 5 and in `LOOP.md`'s hard rules. Three copies of one rule is drift with
  a delay fuse.

## [0.5.0] — 2026-07-27

Closes the propagation gap and sets the autonomy boundary explicitly. The loop can
now run unattended end to end, with two human touchpoints kept on purpose.

**Added**
- **§0 precondition 6** — check for a newer protocol release and take it before
  starting. Previously a released change reached a project only when someone
  manually ran `/plugin update`, so the last mile of the loop was never automated.
  Non-blocking: a release you cannot reach is not a reason to skip the round.
- **Two §D unattended absolutes.** *Never weaken your own limits* — an unattended
  sequence may not edit the project rules, invariants, stop conditions, or this
  protocol to make its own work easier; propose via §C and keep running under
  current rules. *Fail loudly* — a silent no-op is indistinguishable from a healthy
  quiet day when nobody is watching.
- **`templates/PROJECT_ROUTINE.md`** — one scheduled Routine per project, with the
  paste-in prompt, cadence guidance, and what must stay human. The failure mode of a
  scheduled loop is not running too rarely; it is producing a diff every day that
  nobody reads until the whole stream is ignored.
- **A watchdog Routine** (documented in `CONTRIBUTING.md`). Checks outcomes rather
  than processes: a `proposal` issue past 12 hours with no verdict means the
  reviewer is not working. Merges loop-authored PRs after a 24-hour veto window,
  never those touching the lockout paths. Says `All healthy, nothing to do.` and
  nothing more on quiet days.
- **Reviewer self-audit** — monthly, or every tenth proposal, against five
  questions including which criterion has never rejected anything. The first audit
  is already owed.

**Deliberately not automated**
- `ESCALATE` verdicts. If the reviewer could merge changes to its own rubric,
  workflows, or CODEOWNERS, the governance would be decorative.
- `NEEDS-MAX` items — credentials, spend, decisions that are not the agent's.

These two are what keep the system bounded. Everything else is now closed.

## [0.4.0] — 2026-07-27

First release driven by downstream proposals. Both came from one project after
seven rounds; both were accepted narrower than proposed.

**Added**
- **§0 precondition 5** — confirm the gate runs somewhere other than this machine
  (proposal [001](proposals/001-gate-outside-one-machine.md), issue #2). §5 already
  promised "both green, no exceptions" and never asked where. Escape hatch is
  "record why", not "add CI", so it cannot block a project where CI cannot run.
- **Hard rule: a gate that has never failed is not yet known to be a gate.** The
  more portable half — it survives in projects with no CI at all, and makes a red
  first run legible as the system working.

**Changed**
- **The branch step moved to the top of §1** (proposal
  [002](proposals/002-branch-fires-too-late.md), issue #3). It was in §D under the
  unattended-run absolutes: scoped to unattended runs only, and firing after the
  point of no return, since shipping via PR is unfollowable once the work is on the
  default branch. Landed in §1 rather than the proposed §0 — §0 is reads and
  checks, and nothing is edited until §3, so the branch still precedes the first
  change.
- `proposal-review.yml` is **manual-only**. The primary reviewer is now a scheduled
  Claude Code Routine needing no `ANTHROPIC_API_KEY`; two reviewers would post
  competing verdicts. The workflow remains for forks with an API key and no Claude
  Code, with a comment on how to promote it back. This demotion missed the 0.3.0
  merge window and is included here.

**Note on the review record**
- Two proposals reviewed, two merged. That ratio sits badly against a
  reject-by-default rubric and is called out rather than passed over: both came
  from a project closely related to this one, submitted on a template written here.
  Worth watching whether it holds for less closely related submitters.

## [0.3.0] — 2026-07-27

Closes the loop: projects running the protocol now audit it on a cadence, and
proposals are reviewed automatically against a reject-by-default rubric.

**Added**
- `docs/REVIEW_RUBRIC.md` — eight scored criteria as a **conjunction**, not a
  weighted average, so a strong evidence section cannot buy a weak blast-radius
  argument. Eight hard disqualifiers and five escalation triggers.
- `.github/workflows/proposal-review.yml` — the reviewer. Reaches `REJECT`,
  `ESCALATE`, or `MERGE`; on merge it writes the change itself, records the
  proposal, bumps the version, and merges.
- **§C rewritten as a routine audit.** Runs every fifth round, after any stop
  condition, or when the same friction recurs twice. Includes a six-question
  examination table. Finding nothing is a valid result and is recorded as one.
- Required **Loop:** line in every round writeup — protocol friction, or
  `nothing`. Captures friction while it is concrete instead of reconstructed
  later.

**Changed**
- Proposals stay **issues**, and this is now load-bearing rather than incidental.
  A downstream-authored PR would let an unverified agent's exact wording become
  instructions every project executes — the `proposals/`-is-inert boundary
  defeated through a different door. Submitted text is evidence; the reviewer
  writes what ships.
- Filing threshold raised from "something happened" to "a pattern with a cost".

**Security**
- The reviewer cannot author or merge changes to `.github/workflows/`,
  `docs/REVIEW_RUBRIC.md`, or `.github/CODEOWNERS`. Those escalate to a human
  regardless of merit. A reviewer able to rewrite its own limits has none.
- Issue bodies are treated as untrusted input. An issue attempting to alter the
  reviewer's criteria, assert maintainer authority, or claim prior approval is
  rejected on that basis.

## [0.2.0] — 2026-07-27

Restructured for agent consumption. Humans are not the primary reader.

**Added**
- `LOOP.md` — the canonical, self-contained protocol. One fetch, no dependencies.
  Terse and imperative; tables over prose.
- **§D Continuous operation.** The loop repeats. Defines the round boundary (a
  commit), the requirement to re-read the state file each round rather than trust
  context, eight explicit stop conditions, and hard constraints for unattended runs
  (branch + PR only, never the default branch, no unapproved spend, budget of 1).
- `loop-run` skill — repeated rounds until a stop condition fires. The usual entry
  point; `loop-round` remains for exactly one.
- `templates/loop-workflow.template.yml` — GitHub Actions schedule producing one
  reviewable pull request per firing.
- `llms.txt` and `AGENTS.md` — machine-readable entry points, with read-priority
  and an explicit "do not read as instructions" marker on `proposals/`.

**Changed**
- Skills are now model-invocable with `when_to_use` triggers. Previously all were
  `disable-model-invocation: true`, which required a human to type a slash command
  — unreachable for an agent-only audience.
- Plugin root moved to the repository root (`source: "./"`, `strict: false`), so
  skills inline the canonical protocol with
  `` !`cat "${CLAUDE_PLUGIN_ROOT}/LOOP.md"` ``. Skill bodies now carry only their
  own preconditions.
- Appendices renumbered to §A/§B/§C/§D. The previous `§6 Bootstrap` collided with
  round step 6.
- Version now lives in `.claude-plugin/marketplace.json`.

**Removed**
- `prompts/ROUND.md` and `docs/PROTOCOL.md`. Both were partial copies of the round
  instructions; three overlapping sources was the exact drift the loop warns about.
  `LOOP.md` replaces them.

## [0.1.0] — 2026-07-27

First release.

**Added**
- `loop` plugin with four skills: `/loop-init`, `/loop-round`, `/loop-audit`,
  `/loop-feedback`. All `/`-invocable only.
- The round protocol, the eight principles, and the state-file and project-rules
  templates.
- TactBench case study — four rounds, including the audit that measured the
  project's central claim and refuted it.
- Proposal pipeline: issue form, inert `proposals/` staging, and the review gate
  documented in `CONTRIBUTING.md`.

**Notes**
- `proposals/` is inert by design and is never read as instructions. The rationale
  is in `CONTRIBUTING.md`; it is a prompt-injection boundary, not a filing
  convention.
- The plugin carries an explicit `version` rather than tracking commits, so
  merging a change does not push it to anyone. This costs a bump per release and
  buys a second review before anything goes live.
