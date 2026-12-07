# The automation pipeline (Phase 5, SPEC §10)

How the 2026 season runs itself: what fires when, what each run commits, what happens when a step
fails, and why several non-obvious choices are the way they are. Written so a session with no
conversational context can operate or repair the pipeline.

**Binding refinements live in `docs/PHASE5_NOTES.md`; owner decisions in `docs/DECISIONS.md`
(D29–D38).** Where SPEC §10's original sketch and `PHASE5_NOTES` differ, `PHASE5_NOTES` wins.

---

## 1. The cadence

> ### ⚠ The season is stopped. Nothing below fires on a schedule any more.
>
> **D48 (owner, 2026-11-05), extending D42 (b) to all four workflows, `freeze-integrity` included.**
> Every `schedule:` block is **deleted** from `weekly-predict.yml`, `daily-capture.yml`,
> `weekly-grade.yml` and `freeze-integrity.yml`. `workflow_dispatch` is intact everywhere, so each
> job is still runnable by hand — which is how every failed run this season was recovered.
>
> **No date-conditioned logic was added anywhere**, deliberately: a cron guarded by a date is still
> a cron that fires, and still something that can be wrong about what day it is. The stop is the
> absence of the trigger.
>
> **The times below are the record of what ran**, retained in `season.json`
> `pipeline.schedule_et` and still shape-checked by `tests/test_season_pipeline_config.py`. Read
> this table in the past tense.
>
> **And not only this table.** Every passage in this document that reasons about *when* something
> fires describes the season that ran, and is kept because the reasoning is what a 2027 re-enable
> needs: §1's UTC/EDT rationale and its weekly credit arithmetic, §3's queue-depth and
> tripwire-cadence arguments, and §7's live-mode rule. Each is marked where it occurs. What is **not** past tense is
> everything about what the jobs *do* when dispatched — that is unchanged, and `workflow_dispatch`
> is how they are now run.

| Job | Fired, until the stop PR merged | Does |
|---|---|---|
| **Weekly predict** | Tue 09:17 ET | **catch-up grade first** (CLV sign check per week), then snapshot → quality gate → predict |
| **Daily capture** | Tue 12:50; Wed–Fri 12:50 and 17:23; Sat 05:50 / 08:50 / 09:20 / 12:20 / 12:50 / 15:50 / 16:20 / 19:20 ET (D44, from week 4) | append one line observation per slate game |
| **Weekly grade** | Sun 12:47 ET | finals → grade → CLV sign check → regenerate reports |
| **Freeze integrity** | daily 07:43 ET | frozen-tree assertion + fingerprint + SP+ watch |
| **CI** | push to `main`, every PR | lint, tests, all seven verify targets |

**Tuesday grades before it predicts.** The catch-up covers Sunday/Monday finishers and
postponements, and running it first means a broken grade is found before an Odds credit is spent.

**Both grading paths check CLV signs before committing grades** (`scripts/check_clv.py`, owner
ruling 2026-09-13). `data/graded/` is append-only, so a wrong sign must be refused, not corrected
later. On Sunday a disagreement skips the grading commit and everything after it. On Tuesday the
check runs inside the catch-up loop, once per graded week, and a disagreement **fails the whole job,
claim included**. Skipping only the commit would leave modified graded files in the working tree
and stamp the week's claim `-dirty`. Recovery: fix the code, then re-dispatch (§10).

**Capture is daily, not Saturday-only** — Thursday and Friday games need honest pre-kickoff closes.
Each game's close is *the last observation before that game's own kickoff*
(`data.normalize.odds.closing_observation`), per-game, so the schedule's only job is to have a
recent observation standing before each kickoff window. A single Saturday-morning fetch would
leave a 22:30 ET kickoff with a 12-hour-stale "close", and `closing_observation` would faithfully
report that stale number — CLV noise across the largest part of the slate.

**Two slots per kickoff window (D44, from week 4).** Through week 3 there was one wave per window,
and GitHub's scheduler fired every in-season capture 97–485 min late, so each wave landed after the
window it was meant to precede: Saturday noon games took a 16.7 h-stale close. Each capture slot in
`season.json` now names the window it `precedes` and its `kind`:

* **guarantee**, at window − 6 h 10 min. It clears the worst Saturday lateness observed (309 min)
  by 61 minutes. The lead was 5 h 10 min until review: one minute of margin on twelve samples is a
  point estimate, not margin. A test pins the 370-min lead and exactly one guarantee slot per window.
* **best_effort**, at window − 3 h 10 min on Saturday. Not the median lateness: at that spacing it
  fell 5 minutes after the next window's guarantee (210-minute windows against a 370-minute lead), so
  three pairs of slots were near-duplicates. At 190 minutes every slot is ≥ 30 min from its neighbour,
  and the tail improves: p90 2.80 h at 12:00 and 1.72 h at 15:30 and 19:00. The Wed–Fri 17:23 slot is
  best-effort too, but its lead is only 97 min, and all nine measured weekday samples exceed that —
  it has missed the nominal 19:00 window every time. It is kept because weekday kickoffs mostly run
  19:30 or later, which it does serve.

The cost of the longer lead is about an hour of typical guarantee-close freshness: the guarantee slot
on its own leaves a 3.70 h median close age at the 19:00 window, against 2.70 h at the 310-min lead.
That is what shows on a Saturday where the best-effort slot misses. The 22:30 window is the weakest
of the four under D44 — p90 3.70 h against 3.40 h pre-D44, and P(close ≤ 3 h) of 83% — though its
median still improves, 2.25 h to 1.12 h. D44 carries the full table and the draws behind it.

The **Tuesday 12:50 slot** was added for a reason that turned out not to exist: that Tuesday games
start in week 6. **They do not.** The tracked slate is P4 + Notre Dame (68 teams — SEC 16, Big Ten
18, Big 12 16, ACC 17, and Notre Dame; `data/team_registry.py` is the authority), and P4 slates play
**Thursday, Friday and Saturday**. Across the four claimed weeks the kickoffs are 58 Saturday, 7
Friday, 2 Thursday, 2 Sunday and 1 Monday, the last two in week 1 only. The claim came from a handoff
document, carried unverified, and was never checked against the registry (D46 §(1), appended
2026-09-28).

**The slot stays anyway** (owner, 2026-09-28): it costs one credit a week, it gives Thursday's games
an extra pre-window observation, and removing it is a workflow change nothing forces. Its removal is
a 2027 drawer item. Cost of the cadence: 16 credits a week (15 captures plus the snapshot), with
`odds_budget.expected_weekly_credits` moved to match — *a weekly cost only while the crons
ran; since the stop (D48) a credit is spent only when capture is dispatched, and the budget
key is retained as the record of the expected spend.* The boundary is week 4 (D44); the reports mark
it and never blend the season across it.

### Why the crons were UTC and anchored to EDT

*Past tense since the stop (D48): there are no crons. Kept because the reasoning is what a 2027
re-enable needs, and because the EST flip of 2026-11-01 happened while the crons were still live.*

GitHub cron is UTC and has no date ranges. EDT is UTC−4; EST (from **2026-11-01**) is UTC−5, so a
fixed UTC time lands **one hour earlier in ET** after the flip — always the safe direction for a
pre-kickoff capture. The alternative, two crons with `if: github.event.schedule == '<literal>'`
guards, duplicates every cron as a string literal and silently stops a job the moment the two
drift. The intended ET time is recorded in `season.json`, every run logs its actual ET time, and a
test re-derives each cron from its ET time — so the DST drift is *auditable* rather than silent.

Minutes are never `:00`: top-of-hour Actions crons are the most heavily delayed.

**Lateness is expected and is not fatal.** The preflight *warns* and continues, because aborting
converts a degraded capture into no capture at all. A late observation is simply not selected as
the close for a game that already kicked, whereas skipping loses the close for the whole slate
(owner ruling 2026-08-07, kept by D44).

**The timing guard (D44).** `pipeline_preflight.check_timing` reads `github.event.schedule`
(`CFB_EVENT_SCHEDULE`) to find the slot that fired the run. It judges the run against **that slot's
window on that slot's ET date**. Until week 3 it measured slack against the next window still ahead
*today*, so a capture that missed its window reported "slack" before a later one (13 of 21 missed
captures). A Saturday slot firing after midnight was scored against Sunday, and the Sunday grade
warned every week. Only `capture` is judged; a manual dispatch is labelled `manual`; a cron that is not
in `season.json` warns as config drift. Escalation:

| tier | when | what |
|---|---|---|
| 0 | every capture | a step-summary line: slot, kind, lateness, margin to the window, status |
| 1 | a **guarantee** slot lands at or after its window | a warning plus a `::warning::` annotation naming the window and its games |
| 2 | a guarantee miss | opens or comments on one `pipeline-late` issue per week (`report-failure`, `kind: late`, cooldown 0); the Sunday grade closes it with the week's tally |
| 3 | every Sunday render | capture timeliness line in the report (the report PR) |
| 4 | a guarantee slot misses in 2 or more weeks of any 3 | escalation to the owner (the report PR) |

A best-effort miss stays at tier 0: it is expected by design (owner ruling 2026-09-15). Every run
stays green.

---

## 2. Which week is it?

Two resolvers answer two different questions. Conflating them was a live bug (F2).

* **`resolve_week` / `infer_week_for_date`** — "which week's games are being played today". Used by
  the human `cfb` CLI. Raises outside the season, deliberately.
* **`pipeline_week`** — "which week am I working on". The lowest-numbered week whose `end` is on or
  after today, clamped to the last week. **Never raises.**

The week-1 prediction run is the Tuesday *before* kickoff — **2026-08-25** — which falls inside no
game window, so the game-window resolver raises there and the entire first live cycle would die
before doing anything. Wed–Fri captures on Aug 26–28 fail the same way.

Dates come from `pipeline_today`, which reads the **pipeline timezone**, never the runner's clock.
Actions runners are UTC, and a late-evening ET capture can already be Sunday in UTC: the week-1–3
Saturday 20:23 ET slot was literally `23 0 * * 0`. Under D44 the last Saturday slot is 19:20 ET,
which is 23:20 UTC under EDT but a late run still crosses midnight. A UTC-derived date would file the
observation under the following week.

**Known consequence:** `pipeline_week` returns 1 for every date through 2026-09-07, so the Tuesday
job runs "week 1" twice. The byte-immutable claim already existing is the skip condition, and
therefore also the idempotency guard.

---

## 3. Commit choreography

One push per run; **one commit per artifact tier**. The tiers are D22/D23:

| Tier | Paths | Contract |
|---|---|---|
| **Claims** | `data/predictions/` | byte-immutable forever |
| **Outcomes + derived** | `data/results/`, `data/graded/`, `data/lines/`, `data/quota/`, `data/ratings/`, `data/projections/`, `data/archive/` | append-only, hook-guarded |
| **Renderings** | `reports/` | regenerable; git history is the audit trail |

**`data/snapshots/` is in no tier, and that is the point.** It was listed here as append-only, which
it is not: it is not in the hook's `PROTECTED` list, `write_snapshot` overwrites unconditionally, and
the Tuesday job rebuilds the week's bundle every run. That is exactly why D29 pinned the freeze
gate's vehicle to a byte-for-byte copy under `data/archive/frozen/` — a gate reading the live bundle
would have re-measured the week's data instead of the model. Treat a snapshot as the current input,
not as a record.

| Job | Commits, in order |
|---|---|
| Tuesday | `grading: … catch-up` → `snapshot: …` (+`data/lines`, `data/quota`, **`data/ratings`, `data/projections`**) → **`predictions: … (pre-kickoff)`** |
| Tue–Sat | `lines: … observation HH:MM ET` (Tuesday's from the 12:50 capture, after the claim; D44) |
| Sunday | `results: …` → `grading: …` → `report: …` |

Three things here are load-bearing:

1. **The claim commit stages `data/predictions/` and nothing else.** Its author timestamp *is* the
   pre-registration evidence. No report, snapshot or graded file rides in it.
2. **The snapshot is committed *before* predictions are built.** `model_version` is
   `git describe --tags --always --dirty`; an uncommitted snapshot in the working tree would stamp
   every claim of the week `-dirty`. This ordering is invisible unless you read `utils/version.py`,
   so it is pinned by a test.
3. **The snapshot commit also stages `data/lines/`**, because `SnapshotBuilder` seeds line
   observation #1. Leaving it unstaged means the next capture's commit silently carries this run's
   write.

Empty commits are never created (`git add -- <paths>` then `git diff --cached --quiet`, never
`--allow-empty`). `record_observation` rewrites the lines file every run even when it appends
nothing, but writes sorted, indented JSON — so the bytes are identical and the check correctly
reports "no change".

**Pushes use a deploy key, not `GITHUB_TOKEN`.** `main-protection`'s required-status-checks rule
gates **pushes, not merely merges**: a brand-new commit has no check results, so a direct push is
always refused (*"9 of 9 required status checks are expected"*). Observed live on 2026-08-08 — the
run resolved its secrets, fetched, committed, retried three times and fired its stranded-commit
diagnostic, all correctly, and was refused at the last step. "Deploy keys" is on the ruleset's
bypass list, so `actions/checkout` in the three cadence workflows sets
`ssh-key: ${{ secrets.DEPLOY_KEY }}`. `ci.yml` and `freeze-integrity.yml` deliberately do **not**
take it — they never push (D31, as-built amendment 2).

Consequence, deliberate: **deploy-key pushes trigger workflows** (GITHUB_TOKEN pushes do not), so
every data commit runs CI on `main`. That is why the Tuesday job regenerates `data/ratings/` and
`data/projections/` — `verify-phase-2` requires both for *every built week* (SPEC §3's
derived-artifact invariant), and without them the first snapshot of a new week would turn `main`
red. `verify-phase-3` is unaffected: it reads the pinned vehicle (D29), which the pipeline never
touches.

**A path that does not exist yet is not an error.** `cfb-commit` stages only the pathspecs that
exist: `git add` on a pathspec matching nothing exits 128, and under `set -e` that killed the step
— the Tuesday job stages `data/results data/graded` first, and neither exists until something has
been graded.

**Designed states are not failures.** Distinct exit codes keep the alarm meaningful:
`fetch_lines` **3** = budget refusal, **4** = a scheduled Tuesday capture ran before the predict
job built the week's snapshot (owner ruling 2026-09-15; any other missing snapshot is still 1);
`fetch_results` **3** = no completed games yet, **4** = no
claim for this week yet (the normal preseason state — the Sunday job runs every week, but the
week-1 claim is not written until the Aug 25 predict run). Only anything else fails the job.

**`fetch_lines` 5 is the one non-zero that commits (D46).** The observation reached disk and the
Odds spend did not reach the ledger. It is *not* a designed state — the job ends red and files its
issue — but the observation is committable, so `daily-capture.yml` runs the commit step **before**
"Fail on a real error" and gates it on `rc == '0' || rc == '5'`. That ordering is the fix, not the
exit code: with the failure step first, the commit is skipped as implicitly `success()` and the
runner is discarded with the observation on it, which is exactly what happened under exit 1 and why
D44 records its finding 1 as PARTIAL. Exit **1** still commits nothing — there is no observation to
commit. The balance re-derives from the next response header; the observation never does.

**`dry_run` has no issue side effects, in either direction.** It gates `skip-secrets` and `push`,
and — since the fast-follow batch — the `report-failure` and `clear-failure` steps too. A failing
dry run must not open a live-labelled issue, and a *passing* one must not **close** a real
unresolved failure. The second is the worse half, and for one day only run ordering prevented it.
Rehearsals still belong on a `rehearsal/*` branch so `mode` labels their artifacts (D32).

**Concurrency.** All three cadence workflows share `cfb-pipeline-${{ github.ref }}` with
`cancel-in-progress: false` **and `queue: max` (D46)** — they push to the same branch and must
serialize, and cancelling could tear a run between an Odds spend and `record_quota`, or between two
of the Sunday commits. Every job carries `timeout-minutes: 20` so a hung job cannot hold the group.
Push races are handled by a rebase-retry, safe because every pipeline commit is an *addition* under
an append-only tree.

**`queue: max` is what protects a run that has not started yet.** `cancel-in-progress: false`
protects only a *running* job. The queue default, `queue: single`, keeps **at most one pending run**
per group and cancels the older one when a newer arrives; `max` holds **up to 100**, processed
**FIFO** by the time each started waiting, and cancels only overflow past 100. It may not be
combined with `cancel-in-progress: true`, which is why `false` is stated explicitly beside it. A
cadence group never approached 100 — the busiest day, Saturday, scheduled **8 captures and nothing
else** (the grade cron was Sunday, `47 16 * * 0`, and capture ran Tue–Sat), and with
`timeout-minutes: 20` against slots at least 30 minutes apart, only about two could be pending at
once. *Past tense since the stop: `queue: max` is retained and still governs dispatched runs, where
the depth is whatever is dispatched by hand.*

This closes both shapes recorded below as hazards, because a cancelled run concludes `cancelled`,
which never fires `if: failure()` (`2027_NOTES` §8 item 15 records the same blind spot for
timeouts), so **nothing would have reported either one**:

* **A lost predict.** On a Tuesday the predict can be pending behind the running 12:50 capture when
  a third group run, in practice a manual dispatch, is created. Under `single` the week then had no
  claim; under `max` it waits its turn. **The tripwire stays**, because queueing is not the only way
  a claim goes missing — GitHub drops scheduled runs under load, a predict can fail outright, and a
  claim can land `-dirty`. Detection, in the **then-daily** freeze-integrity job
  (`scripts/claim_tripwire.py`; its own concurrency group, so no cadence run could cancel it). From
  Wednesday to Saturday, once that week's own predict day had passed, it opened a `stage:predict`
  issue if the claim was missing, unreadable, or stamped `-dirty`. **Since the stop the tripwire runs
  only when freeze-integrity is dispatched**, which is the honest statement of it: the detector is
  intact and its code is unchanged, but nothing fires it on a clock. From the stop onward a missing
  claim is not alarmed, and there are no more claims to miss. The stop merged 2026-12-07 00:48 UTC
  as `0a65941`, after the week-14 grade. Week 15 has no tracked games, so it never had a claim
  (D48, appended ruling of 2026-11-26). Watching freeze-integrity itself for a run
  that never happened was considered for this batch and left in the drawer (D48, "explicitly not in
  this batch"). **The two are not the same alarm.**
  A *missing* claim is recoverable: re-dispatching predict writes it, and that run closes the issue
  (`kind: failure`). A *dirty* one is not: a claim is byte-immutable (D22), so a re-dispatched
  predict skips it and succeeds while nothing is repaired, which is why it gets `kind: dirty-claim`,
  a kind `clear-failure` never clears. It stands until the owner rules on it.
* **A lost capture.** On a Saturday under scheduler lateness, two adjacent slots can be pending
  together with a third arriving. Slots are **at least 30 minutes** apart, pinned by a test: at the
  ratified 370-minute guarantee lead, a best-effort slot at the median lateness would have sat 5
  minutes from the next window's guarantee, because windows are 210 minutes apart. The best-effort
  lead is 190 minutes to clear it (D44). Under `single` a dropped capture never reached the
  preflight, so no D44 timing tier fired for it and **nothing detected it at all**; under `max` it
  queues instead. A per-slot count of observations remains the natural detector for the report PR's
  timeliness line, and is now a cross-check rather than the only line of defence.

Whether capture should leave the shared group (serialization then resting on `cfb-commit`'s
rebase-retry) stays **unruled** (`2027_NOTES` §8 item 33). D46 removed the reason that question was
urgent — silent cancellation — not the question itself: the three workflows still serialize, so a
late capture still waits behind a running grade.

**`queue: max` is set on the cadence group only.** `freeze-integrity` has its own group
(`freeze-integrity`) and keeps the default `queue: single`, so a dispatch can still cancel a pending
run of it. That is deliberate: it is a daily idempotent check, the next day's run re-does the whole
of it, and it writes no artifact — the reasons the cadence group needed `max` do not apply.

**The tripwire checks only the week in play.** `pipeline_week` resolves one week, so once the week
rolls over, an earlier week's missing claim is never re-examined. Its Wed–Sat checks were four
independent chances, but if all four were missed — GitHub may **drop** scheduled runs under load, and
a dispatch cancels a pending freeze-integrity run — that week's absence was never alarmed again.
*Since the stop there are no scheduled chances at all; see the paragraph above.*
Verified by walking dates with a missing week-4 claim: 09-23 and 09-26 check week 4, 09-30 and 10-03
check week 5.

**Identity (D30, as amended 2026-08-11).** Commits are authored by
`cfb-pipeline <cfb-pipeline@cfb-predictor-2026.invalid>` with a `Run: <actions-run-url>` trailer. A
project machine identity is not AI attribution (D3); the trailer is the tamper-evident link SPEC §10
wants the commit to carry.

The `.invalid` domain is deliberate and must not be "tidied up" into a real-looking address. RFC 6761
§6.4 reserves it permanently, so it has no MX record, GitHub can never verify it against an account,
and the author renders **unlinked** — the honest rendering for a machine. D30's original address
(`pipeline@users.noreply.github.com`) used GitHub's legacy `<username>@users.noreply.github.com`
form and resolved to a real, unrelated user, so every machine commit showed a stranger's avatar.
Pinned by `tests/test_pipeline_commit_identity.py`. **History WAS rewritten**: the one commit that
carried the old address, `d54ac10`, was rewritten to `745b1cf` under D38 — superseding the D30
as-built amendment's "history is not rewritten" ruling, which was reversed hours after it was
written once the topology proved the rewrite moved no tag. See D38 §3 and §7.

---

## 4. Failure handling (SPEC §10.4)

Every step tees to `$RUNNER_TEMP/pipeline.log`. On failure, `report-failure`:

1. uploads the log plus `git status --porcelain` and the diffs — *what was half-written when it
   died*, the single most useful artifact when a run dies between producing and committing;
2. inlines the last 120 log lines in the issue body, so the issue is useful from a phone;
3. opens **or comments on** an issue deduped by the **label triple** `pipeline-failure` +
   `stage:<x>` + `week:NN`.

### Rule: untrusted values reach a shell through `env:`, never `${{ }}`

Actions substitutes `${{ }}` into a `run:` script **before bash parses it**, so a backtick or `$( )`
in the value executes. This is not hypothetical here — it silently ate two words from a real issue
comment (`` `Sandwich` `` and `` `verify-phase-3` `` were run as commands), which is how it was
found.

The boundary is **who controls the value**, and it is worth stating precisely rather than
pretending no interpolation exists anywhere:

* **Untrusted → must use `env:`.** Anything a non-collaborator can set: issue/PR text, and
  `github.head_ref` (a fork's branch name — git permits backticks in ref names). Both are now
  routed through `env:`. This became live rather than theoretical when the repo went public (D37).
* **Trusted → interpolation is acceptable.** Values this repo produces: `steps.*.outputs.*` from
  `pipeline_week.py` (digits and ISO dates), `matrix.phase` (a literal list), composite `inputs.*`
  passed from our own workflows, and `github.event.repository.default_branch`. One is deliberately
  unquoted — `git add -- ${{ inputs.paths }}` relies on word-splitting a path list.

When adding a step, ask which side of that line the value sits on. If it could ever originate
outside the repo, it goes in `env:`.

**A changed failure mode is never silenced.** The cooldown throttles *repetition*, but it assumed a
repeat is the same failure — the capture job failed on missing secrets, then two hours later on a
rejected push, and the second diagnosis was suppressed because it shared a stage and a week. The
body now carries a signature of the failing line, and a changed signature bypasses the cooldown.

**Dedupe is by label, never by `--search "in:title"`.** GitHub's issue search index is eventually
consistent and lags seconds to minutes — exactly the window in which back-to-back failures need to
find each other. Comments are also cooled down (default 6h), so a job failing all weekend leaves one
issue rather than a hundred comments.

**Recovery closes the issue.** Every cadence workflow ends with an `if: success()` step that closes
the matching issue. Without self-clearing you hand-close issues all season and stop trusting the
label; with it, an open `pipeline-failure` label always means a live problem.

**Not every non-zero is a failure.** `fetch_lines` exit **3** is a budget refusal, `fetch_lines` exit
**4** is a Tuesday capture that beat the snapshot, and `fetch_results` exit **3** is "no games
finished yet". All three leave the job green and commit nothing. `fetch_lines` exit **5** is the
inverse and the only one of its kind: red, and it commits (D46 §(2)).

---

## 5. Budget guard (SPEC §10.5)

One `get_ncaaf_spreads(regions=us, markets=spreads)` call = **1 credit**. Under D44 the cadence
spends **16/week** (15 captures plus the Tuesday snapshot), about 70 a month and at most 76 in
October 2026, against a 500/month tier — so **exhaustion is not the risk, a retry storm is**, which
is what `odds_budget.expected_weekly_credits` exists to detect.

* **Pre-spend refusal** lives in `fetch_lines.py` (exit 3), where the credit is about to be spent.
* **Preflight reports** balance, provenance and burn rate to the step summary. It does *not* gate;
  two gates on one resource eventually disagree.
* **Cross-run memory is the committed ledger** (`data/quota/odds_YYYY_MM.json`, D22/D23 addendum
  2026-08-08): append-only, month-partitioned, and in the repository, so it survives a fresh Actions
  checkout by construction. It **supersedes** the `actions/cache` arrangement this section used to
  describe, which lost the balance on eviction and left the pre-spend guard blind with no signal that
  it had. The gitignored `data/odds_quota.json` remains only as a single-value local fallback.
* **A spend that cannot be recorded is not silent**: `fetch_lines` exit 5 commits the observation and
  then fails the run (D46 §(2)).

---

## 6. The freeze, and the two gates that protect it

`factors/` and `engine/` are hook-immutable, but a prediction is a function of the frozen code **and**
the freeze-exempt `data/` read seam — which has moved model output twice after ratification (A6's
metres/feet fix, the venue-timezone fallback). So the freeze is enforced twice:

* **Path level** — the preflight asserts `git rev-parse HEAD:factors == <freeze_tag>:factors` (and
  `engine`) before any spend. Exact, milliseconds, immune to a whitespace-preserving edit.
* **Behavioural** — `verify-phase-3` hashes what the model produces over the **338-game** tracked
  slate, at **10 decimal places** (D41: the exact hash measures the platform's libm as well as the
  model, and flapped between runner images; the rounded hash held across five environments). The
  exact hash is still printed beside it as the sharper, environment-specific reading. (330 was the
  slate at `v2026-frozen`; it became 338 when exception 1 corrected the fabricated FCS games.)

**If the fingerprint fails, do NOT update the constant.** Either the change was unintended — revert
it — or it was intended, in which case it needs a documented **SPEC §3 exception and a new tag**.

The gate reads a **pinned** vehicle, `data/archive/frozen/2026_week_01_snapshot.json` (D29), not the
live week-1 bundle the pipeline rebuilds. Its own SHA-256 is asserted first, so "the gate's input
changed" reports differently from "the model moved".

**`sp_watch` exists because the fingerprint structurally cannot detect an external event** — it reads
a committed snapshot, so it is a function of the commit. **Both arrivals have already happened:**
returning production on 2026-08-08 (exception 1, tag `v2026-frozen-2`) and SP+ on 2026-08-14
(exception 2, `v2026-frozen-3`, where D10 activated both with no code change, `Sandwich` woke on 114
of 338 games, and model output moved). Each was handled as a SPEC §3 exception with a new tag, which
is what the probe is for. It now watches the ratified baseline `{"sp_ratings": 139,
"returning_production": 136}` and arms on **any** deviation, a shrink included, so it will also fire
on ordinary CFBD revisions. It opens an Issue and leaves the job green: the right response is a
decision process, and a red required check only pressures someone into making the change quietly.

---

## 7. Rehearsals

**Mode is derived from the ref, never from a dispatch input** — a mode that cannot be typed cannot be
mistyped. **`main` ⇒ live, whatever the event.** `rehearsal/*` ⇒ rehearsal (commits get a
` [rehearsal]` suffix and issues a `rehearsal` label). Anything else refuses to run.

*This used to read "`main` + `schedule` ⇒ live", which was never what the code did:
`.github/actions/cfb-setup/action.yml` tests the ref alone and, when the event is not `schedule`,
merely adds a `::warning::` that the run writes real artifacts. The stop makes the distinction
visible — a dispatch on `main` is now the only live path there is, so that warning fires on every
live run from here.*

Rehearsals run on an **unmerged branch** (D32) rather than writing to a separate artifact tree,
because every script then runs its exact production code path with zero flags — a rehearsal that
exercises different code is not a rehearsal. `main` keeps both the pristine gate vehicle and the
untouched week-1 claim slot. CI **fails any PR from a `rehearsal/*` branch**, so rehearsal artifacts
cannot reach the live claim slots by merge.

Sequence: dry-run pass (`dry_run: true`, commits nothing) → full cycle on the rehearsal branch →
failure-injection drill → a second rehearsal from a fresh branch → live Week 1 on `main`.

**Failure injection is environmental only** — an invalid key in the step env, `min_credits`
set absurdly high, a conflicting push. There is deliberately **no `if os.getenv("INJECT_FAILURE")`
branch in production code**: a test seam in the production path is a worse defect than the one it
tests.

---

## 8. `season.json` → consumer

Every key has a consumer; `verify-phase-5` fails if one appears here without one, or vice versa.

| Key | Read by |
|---|---|
| `timezone` | `utils.season_calendar.pipeline_today` / `pipeline_timezone` → all week resolution |
| `freeze_tag` | `scripts/pipeline_preflight.py` (tree-hash assertion), `freeze-integrity.yml` |
| `slate_filter` | documents SPEC §16.1 scope; the dropped-game detector will consume it |
| `schedule_et` | **retained as the record of the cadence that ran (D48)** — still read by `pipeline_preflight.evaluate_timing`, though that slot lookup is unreachable until a re-enable: with no scheduled runs every dispatch is labelled `manual` before it, still shape-checked by `tests/test_season_pipeline_config.py`, and now asserted *against* the workflows: no cron may exist, and any cron that does must match it (`tests/test_workflow_schedules.py`, `scripts/verify_phase_5.py`) |
| `kickoff_windows_et` | `pipeline_preflight.evaluate_timing` (which games a missed window affects); every `schedule_et.capture.*.precedes` must name one (test) |
| `jitter_slack_minutes` | `pipeline_preflight.evaluate_timing` (`on_time` vs `late`, before the window) |
| `data_quality` | `scripts/check_snapshot_quality.py` (per-threshold `fail`/`warn`) |
| `odds_budget` | `fetch_lines --min-credits`, `pipeline_preflight.report_budget` (`expected_weekly_credits` = capture slots + 1, test-pinned) |
| `rehearsal` | the live/rehearsal guard in `.github/actions/cfb-setup` |

`schedule_et.*.cron_utc` is the one deliberately non-executable key — Actions cannot read this file.
**Through the 2026 season the crons were duplicated into the workflows and a test asserted the two
agreed; after the stop (D48) there are no workflow crons**, and the test asserts the inverse: none
may exist, and any that somehow does must still match this key. That is the anti-drift rule a 2027
re-enable needs, kept in the form that survives the stop.

---

## 9. What the Sunday report leads with (D27)

**The report opens with the lean-side split, not a blended headline** — and that ordering is
behaviour, pinned by tests, not a layout preference.

Preseason leans run **195 home / 35 away — 5.57:1, and structural**: `TravelBurden` and
`ConsecutiveRoad` can only ever penalise the visitor, and `Altitude` only advantages the host. A
single blended number over that skew is dominated by how home teams happened to do against the
spread, and is uninterpretable as evidence about the model. That is precisely D17's retired "57.0%
ATS" — a systematic home lean measured and reported as skill.

So every report carries, before anything else: ATS% and CLV **split by lean side**, each with its
Wilson interval; a **naive always-lean-home baseline** over the same games, graded against the
**Vegas line**; and the difference. The away cell is thin (~35 preseason) and the report says so
inline rather than letting a point estimate stand.

The naive baseline is *not* the retired D17 diagnostic, which graded always-home against the
model's **own** contrarian number — that survives under its honest name in
`scripts/grading.py::home_covered_model_spread_diagnostic` and must never be confused with this one.

Validated against an independent oracle: over the 2025 archive the baseline reproduces D17's
separately-recorded **54.4% (160/294)** to the game, and the model's **46.6%**, giving the −7.8%
delta the comparison exists to surface.

*(A temporary D36 gate withheld the Sunday report commit until this landed. It is removed; the risk
is closed at the source instead of held back at the commit.)*

---

## 10. Operating notes

* **After the stop, every run is a manual run.** `workflow_dispatch` is the only trigger left on all
  four workflows (D48). A backfill, a re-grade or a one-off capture is dispatched exactly as it was
  during the season; nothing else changes.
* **If the stop PR had not been merged — the measured fallback (D48).** `pipeline_week` clamps, so
  every date from 2026-12-13 onward resolves **week 15**, and `claim_window_open(15)` stays **True**
  (it gates only the lead edge). What would have happened each week, measured rather than assumed:
  the Tuesday predict would catch-up-grade, rebuild week 15's snapshot and commit it, then **skip
  the claim** — `prediction_exists` is `true`, so the Build-predictions step never runs, and if it
  were forced, `write_predictions` refuses with `FileExistsError` (D22, the weld). Captures would
  spend an Odds credit a run for a slate whose games the books have de-listed. The Sunday grade
  would re-grade week 15 idempotently and re-render byte-identical reports, committing nothing.
  **No artifact is at risk in any of it** — the claim is welded, outcomes are append-only and
  idempotent, renderings are regenerable. The cost of a missed merge is credits, CI minutes and
  alarm surface, not correctness; that is why it is a deadline rather than an emergency.
* **Manual run:** `workflow_dispatch` on any cadence workflow; `week` blank resolves from ET.
  `dry_run: true` runs everything and commits nothing.
* **Backfill a week:** dispatch with an explicit `week`. Explicit always wins.
* **A claim already exists:** the predict step skips. That is correct and not an error — claims are
  byte-immutable forever.
* **Superseded and deleted:** `scripts/setup_cron.sh` (SPEC §10's "audit and supersede"). It was
  already dead — it hard-exited on a missing `automate_weekly.sh` and assumed a `venv/` Phase 0
  removed — and these workflows replace it.
* **Local checks:** `make verify-phase-5`; `python scripts/pipeline_week.py --format human`;
  `python scripts/pipeline_preflight.py --role capture --skip-secrets`.
