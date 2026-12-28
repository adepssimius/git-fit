# Athlete profile

The most load-bearing file in the repo. Every authored week is checked against `time_budget` and
`meeting_budget` below. Values are the user's own; the LLM must never author a week that exceeds
them without an explicit override in `log/`.

## Context

- Father of young kids, full-time job. **Training time is the binding resource** — not fitness.
  Family disruption must be minimized; this outranks training-optimality when the two conflict.
- Wants to get **faster**, not just more durable — a higher aerobic ceiling and tighter easy pace
  both reduce hours-on-course for a fixed distance, which is the time-efficient thing to chase here.
- **Timezone: `America/New_York`.** Recorded 2026-09-19 because the scripts had been using the
  container clock, which runs UTC — so from 20:00 local onward every script believed it was
  already tomorrow. A brief written Saturday evening was dated Sunday and reported a missing
  sleep record for a night that had not happened yet. `scripts/verify_plan.py` and
  `.claude/skills/daily-brief/scripts/brief_context.py` both read this value.

```yaml
timezone: America/New_York
```

- Prior 50k finish on the Ghost Train course (~3 years ago) — course and ultra distance are both
  known quantities, not a leap into the unknown.

## Time budget — hard constraint

```yaml
time_budget:
  weekday_session_max_min: 60      # door-to-door, incl. changing
  # The weekday cap takes the same escape hatch as the long-run cap, added 2026-08-12: a session
  # over 60min is allowed when its frontmatter carries an explicit `budget_exception: <reason>`,
  # up to the ceiling below and no more than `weekday_exceptions_per_block` times.
  # Before this the weekday cap had NO exception mechanism, so a one-off longer weekday session
  # could not be expressed at all — the only ways out were to understate the duration in the
  # plan or to raise the cap for every week. A flagged, counted, visible exception is better
  # than either. The cap exists to protect family time, so if exceptions stop being rare the
  # honest reading is that the cap is wrong, not that the sessions are.
  weekday_session_exception_max_min: 90
  weekday_exceptions_per_block: 4
  weekday_sessions_per_week: 4
  # Night sessions sit outside the weekday cap on purpose: they run post-bedtime, which is
  # the whole reason training/block.md calls night running "free" in family terms. They still
  # cost recovery and sleep, so they get their own ceiling rather than no ceiling.
  night_session_max_min: 90
  long_run_max_min: 240            # default cap — buy durability with the Sunday b2b, not a 6h run
  # A few long runs may exceed the cap, but only a few — the point is that going long stays
  # special rather than becoming the default. A session over the cap MUST carry a
  # `budget_exception: <reason>` field in its frontmatter; scripts/verify_plan.py errors on any
  # over-cap session without one, and errors again if more than `long_run_exceptions_per_block`
  # carry it. That keeps "a few exceptions are fine" honest instead of quietly becoming "every
  # long run drifts long."
  long_run_exception_max_min: 430  # absolute ceiling even for flagged sessions
  # RAISED 400 -> 430 on 2026-09-07, athlete-approved, and recorded as a PACING-MODEL CORRECTION
  # rather than a cap relaxation. AGENTS.md invariant 1b forbids raising the cap to make a
  # session fit, and that is not what this is. The 400 was set when a 50k was modelled at the
  # Big Day's planned pace — 363min for 50km, i.e. ~7:16/km on a negative split. The athlete has
  # since replaced that pacing model with run/walk from the gun at ~8:20/km, walking the hills
  # and the steep descents for damage control (log/2026-09-06.md). Same 50km, 417min moving.
  # The cap did not change; the pace assumption underneath it did, and the ceiling was left
  # describing a race he has decided not to run. 430 is 50km at his real pace plus stops, and
  # nothing more — it does not create room for a longer session than the one it was derived for.
  # If the pacing model changes again, this number is downstream of it and moves with it.
                                   # (a genuine 50k at this athlete's moderate effort is ~6h)
  long_run_exceptions_per_block: 3
  sunday_b2b_max_min: 150
  weekly_total_max_min: 600        # running only; excludes meeting-time trainer/walk sessions
  doubles_ok: true                 # 40-50min easy, pre-dawn or post-bedtime
  lifting_session_min: 60          # 4x/week, 45-60min — see rules/strength-authoring.md

  # SCHEDULING IS OPPORTUNISTIC, NOT FIXED. An earlier version of this file invented
  # "protected windows" including a 05:00 weekday start. That was never the athlete's constraint
  # and is now removed — he is not getting up at 5am. Most runs get fitted into the day as it
  # allows, decided on the day.
  #
  # What actually constrains scheduling:
  #   - the weekly time budget above (hard)
  #   - the blackouts below (hard)
  #   - the strength placement rules in rules/strength-authoring.md (hard)
  #   - a handful of genuinely time-critical sessions, listed below (hard, but only those)
  # Everything else: run it whenever the day allows. Do NOT author sessions that assume a
  # specific clock time unless they carry a `time_critical:` field.
  scheduling: opportunistic

  # The ONLY sessions whose time of day actually matters. Each carries `time_critical:` in its
  # own frontmatter explaining why — see rules/endurance-authoring.md.
  time_critical_sessions:
    - 2026-08-18  # night run — needs full dark
    - 2026-09-05  # BIG DAY — early start so it finishes by noon AND sets up the next morning
    - 2026-09-06  # pre-dawn on 50k legs — 03:00, the whole point is sleep-deprived + dark
    - 2026-09-12  # lap sim 1 — dusk start (~19:00); rehearses the daylight->headlamp
                  # transition and puts ~3h of the session in the dark. Moved here from
                  # 09-19 on 2026-09-07 (possible work travel); absorbs the 09-11 night run
    - 2026-09-16  # bicarb session — needs a 1.5-2h pre-load window before the start
    - 2026-09-26  # night long run — 03:00 start, dark into dawn
    - 2026-10-06  # taper night run — needs dark

  blackout:
    # Friday morning is NO LONGER blacked out (lifted 2026-08-03). Friday is now available
    # training time. It still defaults to easy/rest because rules/strength-authoring.md requires
    # a complete leg-recovery day immediately before the Saturday long run — but that's a
    # training choice now, not a hard constraint, and Friday can absorb an easy session or an
    # upper-body lift when a week needs the room.
    []                      # no hard blackouts

  # CORRECTED 2026-08-12 (athlete): weekend afternoons were listed above as hard blackouts.
  # They are not — they are a PREFERENCE. Weekend afternoons are available training time; they
  # are simply not the first choice, and a session placed there costs family goodwill rather
  # than being forbidden. Schedule mornings by default and say so when a plan spends an
  # afternoon, but do not treat an afternoon session as an impossibility or reshape a week to
  # avoid one. The distinction matters for long runs specifically: a 213-240min session no
  # longer has to finish by noon, so it does not need a pre-dawn start to fit.
  soft_preference:
    - "sat morning preferred over sat afternoon"
    - "sun morning preferred over sun afternoon"
```

## Priority when time is short — running wins (athlete-confirmed 2026-08-12)

**This is a best-effort plan with an emphasis on running.** The athlete is time constrained. The
plan is written as an aspiration, not a contract, and the modality that gets protected when the
day compresses is running.

Order of precedence when there isn't room for everything:

0. **THE PRIME DIRECTIVE — "happy wife happy life" (athlete, 2026-10-03).** Sits above running and
   above everything below. See § The prime directive.
1. **Running** — the prescribed session, at the prescribed intensity.
2. **Meeting-time walking / trainer** — nearly free in family terms, so it survives most squeezes.
3. **Lifting** — first to be cut. See below.

### The prime directive — it exists, but it is the EXCEPTION path, not the normal one

**Athlete, 2026-10-03, on the downhill quad bouts: *"It gets overridden by the prime directive.
'Happy wife happy life.' This was my wife's choice for today."***

**And then the narrowing that matters, same day:** *"Typically if I'm doing something with her it's
something I have already cleared with you or she is just adamant about."*

**Plus the correction that followed immediately, and it is the whole operative point:** *"Told you
about != Cleared with you. This was a thing that I didn't ask about."*

**So there are THREE paths. The tell is whether he asked a question:**

| path | what it looks like | how to handle it |
|---|---|---|
| **He ASKED** — cleared with me | a question: should I, does this work, what does it cost | **give the view.** This is the only path where an opinion was invited |
| **He TOLD me** — notified, not asking | a statement of what is happening. *"Saturday is hers"* | **record and adapt. No opinion.** The decision is already made |
| **She is adamant** | arrives fixed, no notice | same as above, and even less to say |

**Telling is not asking, and treating a notification as a request for input is the error.** Nothing
about *"my wife wants Saturday"* solicits an assessment — it is him telling the plan what Saturday
now is, the same way the work travel in `training/weeks/w17.md` did.

**Do not pre-emptively treat "something with my wife" as beyond discussion either** — when he asks,
answer properly. **The point is to read which mode he is in, not to pick one and apply it always.**

**10-03 was the TOLD path, and misreading it as cleared is what this section fixes.** On 10-02 he
stated that Saturday was his wife's and moved the lap simulation to Friday evening himself —
`training/weeks/w17.md` records it as *"athlete's call"* and *"he chose tonight over Sunday."* **He
announced a decision and re-timed the week around it; he never put the downhill bouts up for
review.** When he invoked the prime directive on 10-03 he was shutting down a retrospective
second-guess of something that had never been a question.

**What this changes, on EITHER path, is how the session gets written up AFTERWARDS:**

| do | don't |
|---|---|
| record it, measure it, and adapt the surrounding days to it | re-open whether it was the right training call once it is done |
| say what it costs and what it buys | frame a finished session as a trade-off he should have made differently |
| re-time the days around it (`rules/progression.md` cut order) | propose moving or shrinking something already agreed |

**On the ASKED path, before it happens, argue freely** — that is what asking is for. **After it
happens, on every path, it is data.**

**The 10-03 debrief got this wrong and is the reason the section exists.** It called the 403 m of
descent a "tension" with the ITB programme's no-new-eccentric-work caution. **The observation about
the files was fair; raising it as a tension was not** — nobody had asked, and the session was
already run. **A finished session is measured, not adjudicated.**

**This is already the shape of the plan elsewhere**, which is why it costs nothing to make explicit:
the **Great Island 5k on 10-11** is in `training/weeks/w18.md` because he is pacing his wife to
sub-30, and that week works around it — including accepting that *"Sunday is no longer a recovery
day"* six days out from the race. **That entry argues about what it costs the week and never once
about whether he should do it. Copy that.**

**It does not mean these sessions are invisible.** They are real load and they still get the full
treatment in `log/` — 10-03's eccentric dose changed what Sunday landed on and put Monday's hip
flexor bout inside a DOMS window. **Measure it fully; just never second-guess it.**

What follows from this, and it matters most for how `log/` and the daily brief are written:

- **A missed lift is an expected outcome of the constraint, not an adherence failure.** Record it
  and move on. Do not escalate a run of missed lifts into a re-author question, do not propose
  cutting the program to "what will actually get done," and do not open each morning by tallying
  them. Week 10 lost three lifts and the 08-12 brief framed that as needing a decision — that was
  the wrong read, and it is the specific thing this section exists to prevent recurring.
- **The 4-day split stays authored as written.** Best-effort means aim high and take what lands,
  not lower the target to guarantee a hit. `strength/program.liftoscript` is unchanged by this.
- **Do not manufacture make-up sessions.** A lift that misses its slot is gone; the placement rules
  in `rules/strength-authoring.md` exist precisely so lifts don't get stacked into whatever gap is
  left. The same applies to a skipped run — see the 08-11 entry, where skipping an easy run to
  sleep was the correct trade and explicitly not something to recover.
- **Liftosaur pointer drift is a permanent consequence of this**, not a bug to chase. The app
  advances by completion and this plan advances by date, so under a best-effort strength policy the
  two will never reconcile on their own. `strength/notes.md` § Pointer drift already says navigate
  by hand; this is why that will keep being true.

Where the emphasis on running does bind: it is an argument for protecting session *quality*, not
just presence. When the week compresses, the threshold and long sessions are the ones to keep
whole — easy volume is the cheapest thing on the calendar and the right thing to spend.

## Meeting time — a separate, mostly-free budget

Meeting time (work calls) can be spent on the bike trainer (aerobic base, non-impact) or walking
(time on feet, race-specific durability). Neither counts against `weekly_total_max_min`, but both
count against recovery — see `training/block.md` § "Why this block looks the way it does" and
rule 5 in § "Reshaping rules" for the full reasoning on why walking is prioritized. (Corrected
2026-08-06 — this pointed at a "Three training currencies" section that doesn't exist in that
file; either a stale rename or a section that was planned and never written.)

**Walking and the trainer are mutually exclusive PER DAY — athlete-confirmed 2026-08-06.** He has
~90-120min of meetings total on a given day, full stop, and can't be walking and on the bike in the
same block. This is stronger than "the pool is shared" — a day that carries the trainer ride
contributes **zero** walking minutes, not a reduced share. The weekly template
(`training/block.md`) fixes the meeting-time ride on **Thursday** every week of the block (see
`endurance/*-meeting-zone2-ride.md`, always a Thursday), so **only 4 days/week carry walking**
(Mon/Tue/Wed/Fri), not 5. `.claude/skills/daily-brief/scripts/brief_context.py` computes the
per-day walking rate against this real 4-day set — don't divide the weekly target by 5.

```yaml
meeting_budget:
  weekly_available_min: 600        # NOMINAL. The walkable share collapsed 2026-09-15 — see below.
  walkable_min: 120                # athlete-stated 2026-09-15: the meetings he can walk during
  default_allocation: walking      # durability is the limiter; aerobic base is already largely built

  trainer:
    # No weekly floor — walking is the stated priority (default_allocation above) and takes as
    # much of the pool as the ramp cap allows; the trainer fills whatever's left. A prior 180min
    # floor was never once met across the block and fought the walking-first intent.
    session_max_min: 90              # hard per-session cap
    intensity_ceiling: "HR Z2"     # 138-151bpm. Never allowed to compete with a run quality
                                   # session. HR, not ZS: bike.ftp_w is null and ZoneSense is a
                                   # running instrument, so HR is the only real target here.
    fixed_day: Thursday              # every week of the block — see mutual-exclusivity note above

  walking:
    # ⚠ SUPPLY-LIMITED since 2026-09-15 at 120 min/week. The ramp below is history, not a plan:
    # the peak it describes was never reached and is no longer reachable. Flat 120 through 10-05,
    # 60 in race week. Do NOT re-ramp toward 465. training/block.md § "Meeting walking, 2026-09-15"
    # carries the reasoning and the decision not to backfill the loss.
    #
    # Original ramp logic, kept because the injury argument still holds at any target:
    # Ramp deliberately — jumping straight to 10h/wk invites plantar fascia / achilles injury.
    # NOTE: the ramp cap is the binding constraint, not the peak target. Starting at 180 and
    # capped at +15%/wk, the reachable peak is ~465-480 min at block weeks 16-17, NOT 600 by
    # week 15. The cap wins; the peak arrives later and lower. Per rules/progression.md, never
    # bust the ramp to hit a target number.
    weekly_min_start: 180          # block week 9
    weekly_min_peak: 120           # VOID as a peak — 120 is the supply, flat. See the ⚠ below.
    weekly_ramp_max_pct: 15        # max week-over-week increase — a GUIDELINE on deliberate volume,
                                   # not a measurable constraint. ⚠ 2026-10-02: he does not start a
                                   # recording for every walk ("not feasible... it's a guideline at
                                   # best"), so WALKING activities from the watch are a FLOOR and a
                                   # ramp % derived from them is a ratio of two undercounts. Apply
                                   # the cap to the planned meeting-walk figures, never to recorded
                                   # minutes. rules/progression.md § Walking ramp has the full note.
    style: "brisk, sustained; incline pad confirmed but meeting-bound — no weight vest, see below"
    # PLANNED per-block-week totals (min), from the endurance/*-meeting-walk-week.md files —
    # corrected 2026-08-06, the previous version of this comment had drifted from the real files.
    # (Relabelled from "ACTUAL" on 2026-10-02: these are plan figures. No actual walking total
    # exists for any week — see the ramp note above.)
    # wk9 180 | wk10 205 | wk11 170 | wk12 — (hiking week, no walk target, see Travel weeks below)
    # wk13 220 | wk14 355 | wk15 405 | wk16 465 | wk17 465 | wk18 300 (taper) | wk19 150 (race week)
    #
    # wk16/wk17 are TIGHT under the 4-day rule above: 465min / 4 days = 116min/day, right at the
    # top of the stated 90-120min/day meeting budget with no slack. If a real week falls short,
    # rules/progression.md's guidance applies (miss the weekly total rather than spike to catch up)
    # — do not quietly redistribute the shortfall onto Thursday, which has zero capacity for it.

  counts_toward_weekly_total: false
```

## Unplanned sessions

Never scheduled in advance; recorded in `log/` after the fact and absorbed into the current week
per `training/block.md` § "Unplanned sessions":

- **Group road rides** with friends → treated as a threshold session (replaces, doesn't add to, the
  week's second quality slot).
- **eMTB spins** → treated as active recovery (motor-assisted, low impact) — a legitimate substitute
  for a Monday recovery run.

## Champion Plan staples — low time cost, kept in the plan

```yaml
heat:
  sauna_available: true            # at the gym; athlete uses it ~20min after any gym session
  hot_tub: false                   # planned purchase, but NOT before this race — don't rely on it
  counts_toward_training_time: false   # post-session at a gym he's already at; costs nothing
  note: >
    Aerobic/plasma-volume benefit only — the race is mid-October in NH, so no heat-acclimation
    block is needed. Athlete enjoys it and will do it anyway; no need to prescribe or budget it.
  hot_weather_fallback: >
    August/September heat sometimes makes outdoor intervals impractical. Treadmill intervals at
    the gym are a legitimate substitute (and put the sauna on the way out). Prefer this over
    running a quality session in dangerous heat — treadmill pace data reconciles fine, see the
    2026-06-12 session in this file's history.
core:
  daily: "1-2 x short core routine"
```

## On the weight vest — deliberately dropped

The Champion Plan calls for weight-vest uphill hiking. That prescription exists for **mountain**
ultras with sustained steep climbing, where vest work builds the specific muscular endurance those
races demand. **Ghost Train is a flat rail trail.** The vest would buy very little here while
adding heat stress in an August/September build, altered gait, and spinal loading — for a course
that asks for none of it. The athlete's instinct that "it sounds hot" is correct.

**Recommendation: don't buy one.** The walking volume already does the durability work, and if
more stimulus is ever wanted, a slight incline is a better lever than added load.

## Travel — 2026-08-22 to 2026-09-01

**Out of state for 11 days**, landing squarely on the biggest build stretch of the block: block
week 11's Saturday long run, the whole of block week 12, and block week 13's first two days.

Constraints while away, and how the plan adapts (see `training/block.md` § "Travel weeks"):

| Lost | Adaptation |
|---|---|
| Race-course access | Nothing on-course until the Big Day (Sep 5), 4 days after returning — that session is unaffected |
| The bike trainer | Thursday x-train becomes an easy run; a hotel-gym bike or elliptical is the better substitute if one exists |
| Measured routes / track | Distance-based sessions rewritten as **time-based** so they work on any unfamiliar route |
| Reliable gym access | Bodyweight strength fallback — see `strength/notes.md` |
| A single long-run block | **Long runs split across two consecutive days**, per the athlete's own preference. Less stimulus than one long effort, but genuinely ultra-specific, and far more robust to travel logistics |

Meeting-time walking continues — the source changes (airports, exploring, hotel treadmill) but the
weekly ramp target and the 15%/week cap still apply.

```yaml
travel:
  - start: 2026-08-22
    end: 2026-09-01
    affects_block_weeks: [11, 12, 13]
    course_access: false
    trainer_access: false
    gym_access: uncertain
    long_runs: split_across_two_days
```

## Crewing — UNCREWED (athlete decision, 2026-09-07)

**He is running this race uncrewed.** Directive, not an inference: *"Assume uncrewed. I might have
a pacer for one lap."*

**This file and `races/2026-10-17-ghost-train/race.md` were written throughout on an assumption of crew
contact every ~12km.** `grep -l crew` returns 19 files. Everywhere "crew stop" or "crew bag"
appears, read **self-serve drop bag**, at the start/finish and at the 7.5mi turnaround — both of
which take drop bags (athlete-confirmed) and both of which are full-service aid stations.

**The logistics are covered by the race itself**, which on a looped, well-stocked course is close
to the best case for running solo:

| station | position | stock |
|---|---|---|
| **Start/finish** | 0 / 15mi | full — *"all kinds of good food"*, candy, soda, Tailwind; **drop bag** |
| mid-out | 3.75mi | snacks and drinks, candy/soda/Tailwind |
| **7.5mi turnaround** | 7.5mi | full — *"all kinds of good food"*, candy, soda, Tailwind; **drop bag** |
| mid-back | 11.25mi | snacks and drinks, candy/soda/Tailwind |

Consequences already established: warm savoury food needs no crew capability because the end
stations serve it (`log/2026-09-06.md` § Fueling); the carry drops to one inter-station gap plus
reserve rather than thirty hours of gels; and battery restock happens at every drop-bag pass,
~12.1km apart, which is what his run-to-empty light policy assumes.

### What uncrewed actually costs is judgement, and there is one dose of it available

Logistics are solved. What crew also supplies in a 30-hour race is a second brain at the hour the
first one stops working, and the race file leans on that harder than it looks — its continue/stop
decision tree is written to be *"evaluated at every crew stop"* and includes a cognition check for
slurring and poor coordination. **Those are the symptoms the sufferer cannot self-assess.**

**A pacer for one lap is possible and is the single dose of external judgement he will have.**
Spend it accordingly:

- **Put the pacer on a deep-night or late lap, not an early one.** Laps 1-3 he will be lucid and
  the pacer adds nothing but company; laps 5-6 are the *"fatigue plus sleep pressure plus
  darkness"* state the whole block has been built around, and that is when a second opinion on
  feet, cognition and the stop decision is worth most. Full darkness runs **18:30 to 06:35**.
- **The rule is confirmed and it does not bind.** Athlete, 2026-09-07: pacers are allowed
  **from lap 2 onward** (*"not before the second lap, but it's a relaxed race and nobody is going
  to care"*). Lap 2 begins around 24.1km, roughly 3-4 hours in — early Saturday afternoon —
  while full darkness does not start until **18:30**. **Every lap worth pacing is already legal**,
  so the recommendation above needs no latitude from anyone and no exception to rely on. Rule and
  plan agree; enforcement is moot.
- **The decision tree needs rewriting as a self-check regardless.** One paced lap out of five-plus
  does not cover the other four. It should become something fixed and carried — a card in the drop
  bag — not a paragraph to be evaluated by judgement at the exact hour judgement has degraded.

## Course access — a major asset

**Has training access to the northern 6.5 miles of the actual Ghost Train course.** Only the first
mile — the southern end, nearest the race start/finish — is closed outside race day. This is
unusually valuable and the plan exploits it: key sessions run on the real surface with the real
7.5mi turnaround, rather than being approximated locally.

**What this geometry means for training:**

```
race day    START(0mi) ---- aid(3.75) ---- TURNAROUND(7.5mi) ---- back ---- START   = 15mi lap
             └─ closed ─┘
training              STAGE(1mi) --------- TURNAROUND(7.5mi) --------- STAGE
                      └────────── 6.5mi each way = 13mi / 20.9km ──────────┘
```

- A **training out-and-back is 20.9km (13mi)**, not the full 24.1km race lap. Sessions that need a
  true race-lap distance add a short out-and-back from the staging point to top up.
- **The 7.5mi turnaround is accessible**, so the actual turnaround — the thing you hit 12+ times on
  race day — can be rehearsed for real.
- **Crew contact in training lands every 10.5km** (staging point ↔ turnaround) versus every 12.1km
  on race day. Close enough that fueling and crew-stop cadence transfer directly.
- The closed first mile is the one section that will be fresh on race day. It's also the section
  already run in the prior 50k here, so it's familiar rather than unknown.

**Heavy tree canopy over essentially the whole accessible section** (athlete-confirmed
2026-09-07: heavy shade for all but ~1000ft of a 22.6km session). Two standing consequences:
**heat is largely neutralised here** — measured at `shade_pct: 98` on 2026-09-07, WBGT 65.7F
against 70.1F for the same hours fully exposed, so a sunny 76F day on this ground is not the
session that number implies elsewhere; and **it is very dark at night**, admitting no sky glow or
moonlight, which sets the lighting requirement for night sessions and race night higher than
generic night running would (`log/2026-09-06.md` § lighting).

**The course is 10 minutes away**, so travel is not a meaningful constraint — it's effectively
the home training ground, and long runs should default to it rather than treating each trip as a
budgeted expense.

**The athlete's established resupply setup**, which the plan builds on rather than reinventing:

```
  south end of                  CAR                    DROP BAG          north terminus
  accessible section        (resupply hub)                              (7.5mi turnaround)
        |------- 3km -------|--------- 5km ---------|------ 2.5km ------|
        |<---------------- 10.5km accessible section ------------------>|
```

- **Car parked on the trail ~3km north of the southern end** of the accessible section — the main
  resupply point, and the natural start/finish for training sessions.
- **Drop bag ~2.5km from the northern terminus.**
- From the car: north terminus and back = **14.9km** (drop bag passed twice); south end and back
  = **6km**; the full accessible out-and-back = **20.9km**, passing the car mid-session.
- Net effect: resupply every 3–5km in training, versus aid roughly every 6km on race day. The
  existing setup already approximates race aid density — no need to engineer anything new.

```yaml
course_access:
  available: true
  coverage: "northern 6.5mi (mile 1 to the 7.5mi turnaround); first mile closed outside race day"
  travel_min_each_way: 10
  car_resupply_km_from_south: 3
  drop_bag_km_from_north_terminus: 2.5
  full_accessible_out_and_back_km: 20.9
```

## Equipment

```yaml
equipment:
  suunto_watch: true
  hr_strap_polar: true              # RACE-DAY STRAP (athlete, 2026-10-03). Fixed by new battery +
                                    # band; passed 3h27 clean on 10-02. Fresh battery right before
                                    # the race. See § Chest straps
  hr_strap_garmin: true             # works, ZoneSense runs on it (athlete-confirmed 09-10)
  bike_trainer: true                # used during meetings
  emtb: true                        # unplanned, active-recovery only
  ebike_commute: true               # TRANSPORT, not training — see the note below
  road_bike: true                   # unplanned group rides
  incline_walking_pad: true         # CONFIRMED 2026-09-15 — and it adds no minutes. Athlete:
                                    # "I can basically only take meetings on it. I can't type well
                                    # while on it." So the pad is meeting-bound like everything
                                    # else; it does not decouple walking from the call schedule.
  weight_vest: false                # NOT RECOMMENDED for this build — see note below
  gym_access: true                  # for strength/program.liftoscript
  headlamp: "4 available"           # legacy stock; the race setup is the two lights below
  sweat_rate: "low-average"         # informs sodium at the lower end of typical — see rules/fueling.md
  sodium_tolerance: "high"          # athlete-confirmed 2026-09-20: "I tolerate sodium well in
                                    # general." A SEPARATE axis from sweat_rate — see below
```

### E-bike activities: the athlete's own labels separate transport from training (2026-09-12)

**Recording convention, athlete-proposed and adopted.** He rides an e-bike to collect his kid from
school; that appears in `workouts_list` as a real activity and is indistinguishable from training
by the numbers alone. **The feed cannot tell a school run from a ride, so the label does it:**

| recorded as | meaning | counts as load |
|---|---|---|
| **e-MTB** | a ride — unplanned, active-recovery only | **yes**, per `training/block.md` § Unplanned sessions |
| **e-bike + commute type** | **transport** | **no.** Not a session; triggers no week adjustment |

Athlete, 2026-09-12: *"picking my kid up from school, 3.2 miles round trip on what is mostly an
electric moped with pedals. I don't have to work hard and I don't leave HR Z1."*

**Why this is written down rather than left to judgement.** On 2026-09-12 a daily brief found a
1h42 e-bike activity inside what `log/2026-09-11.md` had recorded as a full rest day, and treated
it as unplanned training load requiring a week adjustment — the day before the block's largest
session. It was the school run. **The heart rate said so and the reading still went the wrong way**
(avg HR 74, 3.5 km/h), which is exactly why a label beats an inference. **Do not adjust a week for
a commute.**

### ⚠ GUT: trouble drinking from ~3h30, emptying stopped by ~32 km / 4h20 on 2026-09-12 — the block's top risk

**ONSET ~3h30, STOPPAGE ~4h20** (athlete, 2026-09-17: *"I was having trouble taking the water at
about the 3.5 hour mark"*). This section originally recorded only the 4h20 figure. **Use 3h30 when
deciding whether a session is long enough to test the gut** — see `rules/fueling.md` § Where this
gets tested for why that distinction changed a scheduling decision.

**The single most important physiological finding of this block, and it was found at hour 4.5 of a
7h14 session — past where any previous run had reached.**

Athlete: *"I was having trouble hydrating starting about halfway through the front half of lap 2.
My stomach was not emptying so I could not get more fluid in."* Urine output collapsed over the
same window — from roughly every 30 minutes to four low-output stops across a whole lap. **Two
hours after finishing, after a hot bath, he came close to passing out on the stairs: BP 88/55
against a normal of ~112/72**, recovering to 105/65 over an hour on ~1400 ml of oral rehydration.
Read on the scene by his wife, an RN, as vaso-vagal.

**What makes this outrank the ITB, the feet and the lighting: all three of those were clean on the
same session.** The gut is the only system that failed, and it is the one that cannot be worked
around — a stomach that stops at hour 4-5 cannot fuel or hydrate the remaining 20+ hours of a
30-hour race.

**Leading hypothesis — carbohydrate concentration, and it is the variable that changed that day.**
Tailwind High Carb at 90 g per 700 ml is **~129 g/L**; drinks formulated to empty quickly sit
nearer 60-80 g/L. He ran ~90 g/hr of gel on top of it. Every prior long run was gels-plus-water and
none produced this — including ~90 g/hr for 4h19 (09-06) and ~118 g/hr for 3h16 (09-07), both
clean. **Duration is the confound: 7h14 against a previous maximum of 4h19.**

**A correction this forces:** the same session's *"getting sick of gels"* at 4h37 was written up as
palate fatigue. It sits within a kilometre of the emptying failure and is far more likely the same
event — **a gut that has stopped clearing does not want another gel.** The two readings imply
opposite fixes, which is why the distinction matters.

**Standing rules until it is retested:**

- **Dilute the drink.** Target 60-80 g/L, not 129.
- **Urine output is a live signal**, not a post-hoc one. It fell before anything else did.
- **No hot bath after a long effort until drinking normally and urinating normally.** Vasodilation
  on a reduced plasma volume is what turned a fuelling problem into a near-syncope, and it is the
  one part of 09-12 that was wholly self-inflicted.
- **`rules/fueling.md`'s "the rate question is closed" is true to 4h19 and open beyond it.**

**Recovery was clean: urine output normal by the next day, asymptomatic, BP 102/65 against a
112/72 baseline.** He recovers well from it — that is not the same as avoiding it, and the standing
rules above are unaffected.

Full account: `log/2026-09-12.md` § THE REAL FINDING.

### Race carry — Naked band, one flask, and a cup that must not be lost (recorded 2026-09-08)

| item | notes |
|---|---|
| **Naked Running Band** | Waist belt, minimal carry. Matches the lap-sim instruction to *"practise running LIGHT rather than practising a heavy carry"* — correct given aid every ~6km |
| **700ml Sportiva soft flask ×2** | One filled, **one carried empty** (athlete, 2026-09-08). ~50min between aid stations at lap 1-2 pace, ~100min between drop bags — one flask is ample on capacity in October; the second is for the three reasons below |
| **Collapsible cups ×4** | **Required: the race provides no cups.** **Two carried, one spare in each drop bag** (athlete, 2026-09-08). Two on the body is the point — drop one in the dark and he still has one in hand, restocking at the next bag rather than going 12km cupless |
| **Spork** | For aid-station real food and broth. Ties to the 09-07 finding that solid food, not savoury flavour, is what relieves the hunger |

**~~THE CUP IS A SINGLE POINT OF FAILURE~~ — resolved 2026-09-08.** It was: in a cupless race,
losing the only cup means he cannot drink *anything* at an aid station except by decanting into
the flask. Now four cups, two of them on his body. Still worth attaching the carried pair so they
are not dropped in the first place.

**~~One flask forces a choice about what is in it~~ — resolved by the second flask.** Three
things the empty one buys, for ~35g:

1. **Fluid separation.** Tailwind in one, water in the other, rather than picking one and drinking
   the rest standing.
2. **Backup.** Soft flasks split and bite valves fail.
3. **Broth, and this is the one that matters.** `log/2026-09-06.md` established he wants savoury
   food at night, and broth is the standard 03:00 answer — salt, calories, warmth and fluid at
   once. **A cup means drinking it standing; a flask means taking it with him.** That is the
   difference between a 30-second stop and a five-minute one, repeated across several laps.

Dedicate one flask to Tailwind and let the second carry the variable stuff — it will taste of
whatever went in it.

**Race-day kit only.** On 2026-09-12 every gap between the car and the north bag is 5km, so one
flask covers it and the second is redundant there.

**Neither the cup nor the spork gets tested on 2026-09-12.** That session is self-supported from
drop bags: no aid stations, no Tailwind, no broth, no volunteers. Saturday's carry problem (stage
every calorie and every millilitre himself, refill at the car and the north bag) is a different
problem from race day's. Do not count it as having rehearsed the aid-station routine.

### Night lighting — rebuilt after the 2026-09-06 failure (recorded 2026-09-08)

**Full inventory as of 2026-09-08:**

| light | role | cell | status |
|---|---|---|---|
| **Zebralight H600Fc Mk IV**, 4000K high CRI, frosted | Chest — running light | 18650 | **IN HAND 2026-09-14, works** |
| **Convoy S3**, 4000K high CRI (719A) | Handheld — wildlife spotting | 18650 | **IN HAND 2026-09-16, works** |
| **Foursevens**, small high-output | **Emergency**, carried | *different format* | owned |
| **Nitecore NU25 ×2** | Backup, one per drop bag | built-in Li-ion, **not swappable** | owned |
| **Nitecore NU21 ×2** | Backup | built-in Li-ion, **not swappable** | owned |
| **Panasonic NCR18650GA ×10** | feeds both 18650 lights | — | **IN HAND, in use 2026-09-15** |
| **Noxgear chest strap** | **the chest mount** the Zebralight rides on | — | **IN HAND** (recorded 2026-09-24) |
| **3D-printed adapter** | joins the Zebralight to the Noxgear strap. **Glow-in-the-dark filament** — findable if dropped, and it sits under a lamp all night so it stays charged | — | **IN HAND** (recorded 2026-09-24) |

**The chest light is a three-part assembly, not one item: Zebralight + 3D-printed adapter + Noxgear
strap.** Recorded 2026-09-24 because the athlete had to name both when asking for a packing list —
the inventory listed only the light. **All three go in every night-kit list**, and the adapter is
the single point of failure with no spare.

**~~"4 legacy headlamps" as a separate line~~ — CORRECTED 2026-09-12.** There is no legacy stock
behind these. Athlete: *"The 2x NU25 lamps are included in the 4 'legacy' count. The other 2 are
NU21 headlamps."* **The headlamp inventory is four lamps total — 2x NU25 and 2x NU21 — not four
plus two.** Counting them twice inflated the on-hand total from 5 sources to 7.

**The consequence is bigger than the count.** All four headlamps carry **built-in, non-swappable
Li-ion**. Only the two 18650 lights and the Foursevens take cells at all. **So for any session
where the 18650 lights are not carried there is no battery-swapping strategy available** — every
headlamp is a fixed budget of runtime that must start full, and carrying "spare batteries for the
legacy lamps" is not a thing that exists. Charge all four, and treat the count of lamps as the
entire reserve.

**Updated 2026-09-14 — the Zebralight arrived and works.** Athlete: *"I got my zebra light in today
and it works great."* That is the first swappable-cell light on his body, so the paragraph above
now only describes the backup lamps. It also means it missed 09-12 and has **never been run on
trail**. See below for what is still untested.

### ✅ FIELD-TESTED 2026-09-25 — level 5 runtime confirmed, and the swap is a non-event

**The 240min night run was the first time the Zebralight ran past its own level-5 runtime.** Light
on from ~02:50, dead at **05:50** — **a clean 3h00 of on-time against the 2h45 he measured**, so it
beat the pessimistic figure. **Plan level 5 at 2h45 and expect ~3h00.**

**The swap is trivial and that is the important finding.** Athlete: *"Swap was easy, did it without
taking the assembly off. The end cap unscrews."* Done in the dark, on three-hour legs, with the
light still mounted to the Noxgear strap.

**So runtime stops being a constraint on the level choice.** The earlier worry — that 2h45 does not
cover the ~100min interval between bag passes comfortably — is moot when a swap costs seconds and
does not disturb the mount. **Run level 5 all night. Carry cells, not a compromise.** With ten
NCR18650GA on hand and ~13 hours of darkness, that is roughly 5 cells for the night at level 5 and
he owns twice that.

**The one thing that did fail was the TIMING, not the kit.** The swap was planned for ~05:30,
deliberately ahead of the first step-down; he ran to 05:50 and got caught in the dark. **On race
night this is a lap-boundary task, not a "when I notice" task** — the light gives no warning he can
act on, and the trail is where he is when it goes.

### ⚠ One cell came up short — 000-102, 2026-10-02 lap sim 2

**Cell 000-102 gave about 2h25 on level 5**, from the 18:52 start to the north turnaround —
**20-35 minutes under the 2h45 plan figure** and well under the 3h00 measured on 09-25. Athlete: fully
charged, level 5, but charged about a week earlier rather than the day before. **A week on the
shelf doesn't explain it** — these cells lose roughly 2-3% a month in storage, a couple of minutes,
not thirty. **Most likely 000-102 just holds less than the 09-25 cell.** One data point
(`log/2026-10-02.md`).

- **Plan each cell at 2h15 until 000-102 is benched.** Ten cells against ~13h of darkness is still
  ~6 needed, so there are spares.
- **Don't stage 000-102 first on race night.** If the bench run confirms it's weak, put it in the
  backup light or retire it.
- **Bench test:** charge the day before, run level 5 at home, time it. Near 3h00 = fluke; near 2h25 =
  weak cell.
- **Record which cell goes in when** from now on, by serial — the 09-25 cell's serial wasn't
  written down, which is why there's nothing to compare 000-102 against.

### Power — one cell format, three roles (recorded 2026-09-08)

| item | notes |
|---|---|
| **Yanii PD2 power bank** | Takes **18650 cells**, USB-PD in and out — charges cells *or* discharges to USB |
| **USB-C cables, right-angle both ends, 0.5m ×n** | Short enough not to flap; the right angle removes the lever arm that snaps USB-C ports when something tugs in a waistband |

**This is the payoff of standardising on 18650, and it went further than the original goal.** The
same NCR18650GA cells now feed the Zebralight, the Convoy **and**, through the bank, everything
USB — watch, phone, the NU25s. One chemistry, one format, one spares pile.

**With ten cells he will almost certainly never recharge one mid-race** — he will swap. An 18650
does not meaningfully charge in a 30-second stop. **So the bank's real job is USB output**, and
cell-charging is a nice-to-have for dwell time rather than something to plan around.

**Weight:** cells are ~48g each, so the bank probably lives in the start/finish bag until dusk
rather than riding from 09:00.

**~~Watch runtime over 30 hours~~ — answered 2026-09-08.** Athlete: *"my watch will be fine over
30 hours if I remember to charge it beforehand."* Runtime is not the constraint; no mid-race
charging is planned for it.

**The residual risk is in his own sentence: remembering.** That makes it a race-week checklist
item rather than a gear question — **charge to full the night before, and do not run with it on the
Friday**, since starting a 30-hour race at 85% is the realistic failure mode rather than the watch
being incapable. Belongs on the packing list in
`endurance/2026-10-16-pre-race-shakeout.md`.

**The emergency light being on a different cell format is deliberate and correct.** It is the
backstop against a *systemic* failure — every 18650 flat, or the bag holding them lost — which a
same-format backup would not survive. A primary cell (CR123) is the right chemistry for that role:
it holds charge for years sitting unused.

**Open, and both are checks rather than purchases:**
- **~~Nothing is on his head~~ — DECIDED 2026-09-08, no headlamp.** Athlete: *"I'm not going to
  run with a headlamp. I'm going to run with the zebralight and my flashlight will be readily
  accessible if I need light in a given direction."* Raised twice and answered decisively; it is
  a choice, not a gap. **And it suits the actual task better than a headlamp would** — a headlamp
  points where the face points, so spotting something in side brush means turning the whole head,
  while a handheld is simply aimed. The one job the light exists for is the job the handheld does
  best.
  **Carried in a side stretch pocket on the Naked band** (athlete, 2026-09-08) — reachable
  one-handed without breaking stride, which is the requirement.
  **Consider tethering it.** The Convoy is the *only throw light on his body*: the Zebralight is
  flood, the Foursevens is emergency, the NU25s are in bags. A metal light can work its way out of
  a stretch pocket over hours of bouncing, and losing it means no wildlife spotting until the next
  drop bag ~12km away. A wrist lanyard or a short tether to the band removes that for nothing.
  **~~Check on 2026-09-12 whether it stays put over seven hours.~~ — DID NOT HAPPEN.** The light
  was not here. Moves to 09-26 along with everything else it was going to test.
  **Failure path is still covered:** the NU25s are banked, so a dead chest light means a head
  option at the next bag.
- **Charge both NU25s before race day and verify the Foursevens' cell.** The NU25 battery is built
  in, so its runtime is fixed and it self-discharges in storage; a Foursevens that has sat on a
  rechargeable may be flat exactly when it is the last light working.

The old setup died mid-session: two of three lights flat inside **4h26** of darkness, against
**~12.1 hours** on race night (`log/2026-09-06.md`). Replaced with a two-light, one-cell system.

| role | light | notes |
|---|---|---|
| **Handheld — wildlife spotting** | **Convoy S3**, 18650, **4000K high-CRI** (719A emitter, Nichia-519A class) | Throw. Used intermittently |
| **Chest — running light** | **Zebralight H600Fc Mk IV**, 4000K high CRI | Frosted = pure flood, no hotspot. Chest mount gives ground texture that head-height light flattens. **In hand 2026-09-14.** Untested on trail — see § Night lighting |
| **Cells** | **Panasonic NCR18650GA ×10** | ~3500mAh, flat-top unprotected. Chosen specifically so one cell type feeds both lights |

### ✅ Convoy arrived 2026-09-16 — the lighting kit is complete

**Athlete, 2026-09-16:** *"convoy came in. it works great."* Ordered 09-08. **Every light in the
race setup is now in hand**, and the gap described below is closed.

**What it still owes: a field test.** Beam on real trail, retention in the Naked band's side
stretch pocket over hours, one-handed retrieval at pace, and the tether decision. It missed
09-12, so `endurance/2026-09-26-night-long-run.md` is the last session before the taper that can
test any of it. **That deadline is unchanged by its arrival.**

**⚠ Before the planned high-mode runtime test, read the LVP bullet below.** The athlete intends to
run it on high to measure output. This file already flags that the GA is an *unprotected* cell and
that whether the Convoy's driver has low-voltage protection **depends on the driver** — so running
one flat in it on purpose risks a damaged cell that is then unsafe to recharge. **The Zebralight
tests answered the useful question without going to zero: time to first meaningful drop, not time
to empty.** The lux sensor shows a decline the moment it starts; stop there. A number for "how long
until it dims" is what the drop-bag plan needs, and it costs no cell to get.

**Original entry, kept for the record:**

**Ordered 2026-09-08, still not delivered a week later.** Athlete, 2026-09-15: *"nope not here
yet."*

**This file already states what its absence costs**, in the tethering note above: *"The Convoy is
the only throw light on his body: the Zebralight is flood, the Foursevens is emergency, the NU25s
are in bags."* The task it exists for is the colour-discrimination one — picking a porcupine out
of brown brush at the trail edge — and on 09-06 that encounter forced him to slow enough to
contaminate the session's pace average.

**Whether the Foursevens could stand in for it is not recorded.** This file logs it only as
"small high-output, emergency, different format" — no CRI, no beam profile, no runtime. That is a
gap in the record, not a judgement about the light.

**The deadline is 2026-09-26, not race day.** `endurance/2026-09-26-night-long-run.md` is the last
session before the taper that can field-test it: the beam on real trail, retention in the Naked
band's side stretch pocket over hours, and one-handed retrieval at pace. It has already missed
09-12, which is why the seven-hour retention check above never happened. **If it is not here by
09-26 it goes into a 30-hour race untested, and the tether question goes with it.**

**WHY HIGH CRI OVER BRIGHTNESS — the athlete's reasoning, and it is better than the generic
argument.** 2026-09-08: *"high CRI is more important than brightness since the porcupines hide in
the brush to the side of the trail so I have to pick them out by color."*

**That is a colour-discrimination task, not an illumination one.** Picking a brown animal out of
brown brush at the trail edge is not solved by more lumens — it is solved by rendering the colour
difference between animal and vegetation, which is exactly what CRI measures. He has had several
night-time porcupine encounters on this course; on 09-06 one of them forced him to slow enough to
contaminate the session's pace average. **Accept the 10-20% output penalty high-CRI neutral emitters
carry. It buys the thing the light is actually for.**

**Cell standardisation is the point of the whole system.** One cell type means every spare is
fungible in either light — no sorting in the dark with cold hands, which is what a mixed-format kit
costs at 03:00. Two spares carried on the body; the night's full supply in the drop bag, restocked
at every pass (~12.1km apart, ~7 passes across the night).

**Policy: run cells to empty, swap reactively** (athlete decision 2026-09-07 — see
`log/2026-09-06.md` for why scheduled swapping was rejected: it wastes partial charge and needs
*more* cells, and redundancy already means a dead light is never darkness). **One exception —
start the dark section on fresh cells.** Beginning 12 hours of night on a part-used cell is the one
avoidable failure here, and dusk is a drop-bag point in daylight.

### ✅ RUNTIME MEASURED — 7h20 to first step-down on level 4 (2026-09-16)

**Athlete, 2026-09-16:** *"The zebra light has finally dimmed, 7 hours and 20 minutes after test
start."*

Hallway test against a Zigbee lux sensor logging to Home Assistant, so the step-down is a logged
shelf with a timestamp rather than an impression. Started on a fresh NCR18650GA at 9,663 lux,
**paused mid-test** while the cell came out for the 09-14 trail run and went back in afterwards.

**The light has six levels — low 1/2, medium 1/2, high 1/2. This test ran level 4 (medium 2).**

**Runtime has stopped being the constraint, and that is the headline.**

| | |
|---|---|
| Measured, level 4 | **7h20 on-time to first step-down** (+/- 5 min) |
| Continuous darkness on race night | **12h05** |
| **Between drop bags** | **~100 min** |

**7h20 is 4.4x the interval between chances to swap a cell.** Two cells cover the whole night with
2h35 to spare, and he has ten. **The 2026-09-06 failure mode — lights going flat mid-session, two
of three dead inside 4h26 — is closed at this level.**

**But level 4 is not his working level.** Running with it on 09-14 he found **medium 2 workable but
preferred level 5 (high 1)**, so the measured number belongs to a setting he does not intend to
use. A retest at level 5 is planned and is his own call.

**Level 5 MEASURED: 2h45** (athlete, 2026-09-16) — his pessimistic reading of the logged result,
so treat 2h45 as a floor rather than a midpoint. **Level 5 is the level he actually intends to
run**, having found level 4 workable but preferring 5 on trail.

**It changes the cell budget from trivial to real, and it still works.**

| | level 4 (measured) | level 5 (measured, pessimistic reading) |
|---|---|---|
| per cell | 7h20 | **2h45** |
| vs the ~100min bag-to-bag interval | 4.4x | **1.65x** — 65 min of margin |
| cells to cover 12h05 of darkness | 2 | **5** (4 cells = 11h00, short by 65 min) |

**Five of ten cells go to the chest light**, leaving five for the Convoy and the power bank. That
is workable and it is no longer a joke — at level 4 runtime was a non-issue, at level 5 it is a
budget. Two consequences:

- **The run-to-empty policy still holds** because a cell outlasts a bag-to-bag leg by 65 minutes
  and he carries two spares on his body. A cell dying mid-leg is expected roughly every other leg
  and is exactly what that policy is for.
- **Cold eats into this.** `log/2026-09-06.md` notes October degrades battery capacity, and 2h45
  being the *pessimistic* number is doing useful work there. Do not plan against a rosier figure.

**Both levels are now measured and the runtime question is closed.**

### Spares live in the power bank (athlete plan, 2026-09-16)

Athlete: *"I'll probably just use the cells carried in my power bank as the spares. I don't plan on
needing the power bank except for one top up mid-race."*

**This is the right shape and it follows from what this file already says**: the bank's real job is
USB output, cell-charging mid-race was already dismissed as a nice-to-have, and the same
NCR18650GA feeds the light and the bank. So the bank stops being a separate item to carry and
becomes **the spares carrier that also does one phone top-up.** It rides from dusk, which is when
the lights start to matter anyway.

**The bank holds 2 cells** (athlete, 2026-09-16), which lands exactly on the existing
two-spares-on-the-body policy. **The bank IS the spares carrier. Nothing else needs to ride.**

**~~Only one of the two can ever be partial.~~ — WRONG, corrected by the athlete 2026-09-16.**
*"The top up drains both simultaneously."* So a top-up leaves **two partials**, not a fresh cell
and a partial. No designated-top-up-cell rule can fix that, and none is needed — see below.

**The pack holds roughly one full phone charge and nothing else.** Pixel 10 Pro XL, 5200 mAh.

| | |
|---|---|
| 2 x NCR18650GA | 6,900 mAh @ 3.6V = **24.8 Wh** |
| Phone, empty to full | 5,200 mAh @ ~3.85V = **20.0 Wh** |
| Delivered at ~85% conversion | **~21 Wh — about one full charge** |

Assumes ~85% buck/boost efficiency; 80-90% moves the answer by a few percent and changes nothing.

**What a top-up costs in light, with 2h45 as a full cell:**

| top-up | each cell left | light per cell |
|---|---|---|
| 25% | 76% | **2h05** |
| **40%** | **62%** | **1h42** |
| 50% | 53% | 1h26 |
| 75% | 29% | 0h47 |
| 100% | 5% | **0h08** |

**~~~40% is the line and a full charge is the thing to avoid.~~ — struck 2026-09-16. There is no
line.** Athlete: *"don't matter. I still have the battery in the convoy plus an entire spare
light."*

**The table above treats the two bank cells as the whole reserve, and they are not.** On his body
at any moment: the Zebralight's running cell, two in the bank, **the Convoy's own cell**, and the
Foursevens on a different chemistry — with an NU25 waiting in every drop bag. Drain both bank cells
to 8 minutes and the Convoy's cell is still a full 2h45 for the chest light, the Convoy is still a
light, and the next bag is at most ~12.1km away. **That is this file's own standing argument:
redundancy already means a dead light is never darkness.**

**And the simplest fix retires the question entirely** (athlete, 2026-09-16): *"if my phone needs a
top off then I just take one extra cell in addition to the bank."* **A third cell costs ~48g** and
covers the whole top-up out of pocket, so the two bank cells stay untouched as light spares.

**So: two cells in the bank from dusk, plus a third if the phone looks like it will need feeding.
Top up to whatever is useful and do not budget against it.** The table stays as reference for what
a top-up costs in light, not as a rule to follow.

**Not in the table and both eat into it:** October cold, and the fact that 2h45 is already his
pessimistic reading.

**7h20 is cumulative ON-TIME, +/- 5 minutes** (athlete, 2026-09-16) — the mid-test pause is
already subtracted. The number is usable directly in a drop-bag calculation.

**Open items:**
- **Low-voltage protection, and it interacts with run-to-empty.** The GA is an *unprotected* cell,
  so nothing in the battery stops an over-discharge — the light has to. Zebralight has LVP built
  in; whether the Convoy's driver does depends on the driver. **Worth confirming before running a
  cell flat in the Convoy on purpose**, or the cost of the test is a damaged cell that is then
  unsafe to recharge.
- **What goes on his head.** The H600Fc is pure flood on the chest; a chest light alone leaves
  nothing where he turns to look. A dim headlamp alongside solves it and he already owns four.
- **~~Measured runtime at working brightness.~~ — DONE 2026-09-16 at level 4: 7h20 to first
  step-down.** See the section above. Still open only for **level 5 (high 1)**, which is the
  level he actually prefers. Original note kept below because its reasoning is what made the
  test give a usable number:
- **Measured runtime at working brightness — and it is an INDOOR test, not a field one**
  (athlete's correction, 2026-09-08). Controlled, one output level, no variables; the field would
  give a muddier number because levels change. **"Runtime" is also not one number for a
  Zebralight** — it regulates, then steps down. The figure that matters is **time to first
  meaningful step-down** at his working level, which is when the light stops being the light he
  planned for. Time-to-zero is much less useful.
- **What 09-12 uniquely tests is everything runtime is not:** beam pattern at speed on real trail,
  chest-mount stability over hours, mode changes with gloves on while tired, the daylight-to-dark
  handover, a cell swap with cold hands, Convoy retrieval from the side pocket at pace.
- **~~Zebralight ordered 2026-09-08, arrival uncertain.~~ — RESOLVED 2026-09-14.** It arrived and
  works. It did miss 09-12, so the predicted cost was paid exactly as written: **runtime is still
  testable indoors any evening, but the chest-light ergonomics have not been tested at all.**
  Nothing about beam pattern at speed, chest-mount stability over hours, glove-on mode changes, or
  the daylight-to-dark handover has been checked on this light. **`endurance/2026-09-26-night-long-run.md`
  is now the first and only session before the taper that can test any of it.**
- **~~Open, 2026-09-14 — what else is in hand?~~ — CELLS RESOLVED 2026-09-15.** The
  **NCR18650GA cells are delivered and in use.** He swapped one cell out for the trail run and
  put the original back to resume the runtime trial, and he tracks them in an inventory system
  with printed tags: *"I have an inventory control system for these. I print tags to identify
  them."* **So cell identity in the field — which one is fresh, which one came out at the DPW —
  is already solved and needs nothing from the race plan.**
- **Still open: the Convoy S3.** Never mentioned as arrived. It is the only throw light on his
  body and the wildlife-spotting tool, so its absence is a real gap rather than a spare.
  Confirm before writing the 09-26 kit list.

### Chafing — no history of it; shields are cheap insurance (recorded 2026-09-07)

**He has had no failures or near-failures with nipple shields.** Athlete's own words, correcting
an earlier draft of this section: *"It's just cheap insurance if I do start having problems to
have a pair where I might need them."*

**Recorded so it is not misread later.** He stages two spare pairs in each drop bag, and a first
version of this section read four staged pairs as evidence of a recurring problem. It is not.
**Provisioning is not history** — a cheap, weightless item staged redundantly says something about
the cost of carrying it, not about how often it has been needed. Chafing is currently a
**non-issue** for this athlete and there is no data suggesting otherwise.

Two notes that survive anyway, both cheap:

- **Adhesive fails when wet**, and mid-October in NH across 30 hours makes rain or heavy dew live.
  If shields are ever going to be needed it is on a wet night, on skin that has been sweating for
  hours — not on a fresh application.
- **The Aquaphor already staged in both bags is the fallback**, with tape behind it. Nothing extra
  needs staging.

## Chest straps — the Polar is FIXED and is the race-day strap (athlete, 2026-10-03)

**Current state, and it replaces the verdicts below.** The new battery and new band, changed
together, fixed it. **Lap sim 2 on 2026-10-02 ran 3h27 on the Polar with no HR gaps over 10 seconds
and no step larger than 20 bpm inside 5 seconds** — past the 1h27 point where it failed before and
past the 90-minute bar this section set for a valid test (`log/2026-10-02.md`).

**Athlete, 2026-10-03: "Polar becomes my race day preference. It just needs a new battery right
before the race."** So:

- **Race day: the Polar, with a fresh battery fitted in race week.** A sagging cell was one of the
  two suspects, so the battery goes in new rather than trusting this one for 30 hours.
- **The Garmin still works** and ZoneSense runs on it. No backup strap is wanted (below) — his
  backup is running by feel.

The history below is kept because the reasoning is what gets reused.

### History — the Polar was retired on 2026-09-12, and stayed in rotation

`athlete/zones.yml` requires a chest strap: ZoneSense does not run on optical wrist HR, so the
strap is the instrument the primary live target depends on.

**Settled, and not open:**

- **The Garmin is the working strap and ZoneSense runs on it.** Athlete, 2026-09-10: *"I have
  historically used the Garmin for exactly this type of training. ZoneSense works fine."*
  `log/2026-09-10.md` carries a struck line asking him to confirm this, with the note that it
  should never have been written. **Do not raise it again** — and if it somehow comes up, the
  answer is in `workouts_list`: a `DYNAMIC_DFA` entry in a session's `tssList` means ZoneSense was
  running. The 09-20 Garmin session has one.
- **The Polar is the fault, and the verdict is RETIRE.** `log/2026-09-12.md` § "THE HR STRAP
  QUESTION IS ANSWERED": seven hours on the Garmin during the 50k, clean, against a Polar that
  failed at 1h27 of an easy 2h run. A $20 replacement strap ends the thread.

**The live problem is that the retired strap is still being worn.** He ran 09-19's 110min long run
on the Polar and it produced the same failure a third time — 66-67 bpm steps inside 20 seconds, a
~24 minute dropout, and long stretches reading out of `ZS Z1` on a run he rated RPE 3. That session's
HR and ZoneSense are void (`log/2026-09-19.md`).

**~~Race-day: the Garmin is the strap.~~ — SUPERSEDED 2026-10-03: the Polar is.** ~~The Polar is not a spare.~~

**No backup strap is wanted — athlete decision, 2026-09-20.** *"I don't need a backup strap. My
backup is running by feel."* He has run this course before and paces off effort; a dead strap on
race day costs him the ZoneSense target and nothing else. **Do not propose buying a second strap
again.**

**He will wear the Polar on non-critical runs to troubleshoot it, and that is deliberate.** *"My
general plan is to troubleshoot with the polar on non-critical runs, so don't complain if I decide
to wear it."* **A Polar session is a test, not a mistake** — log its data as void and move on
without flagging the choice.

### Troubleshooting order, and why the test length is the hard part

**The failures are late-onset**: 1h27 into an easy 2h run on 09-10, and around the 55min mark on
09-19. **A short run cannot clear this strap.** A clean 45min would be a false all-clear, which is
worse than no test because it would earn trust the strap has not.

**So a valid test is 90+ minutes on a run that does not matter.** In block week 16 that rules out
Mon-Thu (45/49/57/40min) and Saturday's 240min night run, which is ZoneSense-governed and gets the
Garmin. **First valid slot: Sunday 2026-09-27, the 140min back-to-back.**

**Battery AND elastic band together, in one go — athlete decision, 2026-09-20.** *"I'll just do
both. They are both cheap troubleshooting steps and I just want a functional strap."*

**This is the right call, and not only because both are cheap.** Testing one variable at a time
needs a 90+ minute non-critical run per variable, and there is only one before lap sim 2 (Sunday
09-27); the next would land in taper, when the runs are too short to reach the failure onset.
**Sequential testing runs out of slots before it runs out of variables.** Changing both at once is
the only version that finishes before race day — and if it still fails, both are eliminated in a
single test and the answer is retirement.

| step | change | why |
|---|---|---|
| **1** | **new battery + new elastic band, together** | the battery is the one variable that can be eliminated outright, and a sagging cell produces exactly this late-onset dropout-and-oscillate pattern; the band is the consumable on a Polar (the pod is not), and stretched elastic loses contact pressure as he gets sweaty, which fits late onset just as well |
| 2 | retire it | `log/2026-09-12.md` already reached this verdict once. With both variables gone, a third failure is the pod, and the pod is not worth chasing 4 weeks out |

**He is not buying diagnostic information here and does not want any** — the goal is a functional
strap, not a root cause.

**Scoring a test run needs no judgement from him.** Pull the session and check two things:
`DYNAMIC_DFA` present in `tssList` (ZoneSense ran), and no HR step larger than ~30 bpm inside 30
seconds. Clean on both **past the 90-minute mark** and that step was the fix.

**✅ RESULT, 2026-10-02 lap sim 2: clean on both, for 3h27. Step 1 was the fix.**

## Fast finishes — read them as a good day (athlete, 2026-10-03)

**He negative-splits the end of a long effort when he has it in him, deliberately.** *"You know I'm
gonna negative split at the end of a long effort if I have it in me."*

- **Mid-run: don't flag a speed-up near the end as a pacing problem** and don't tell him to check
  ZoneSense over it. On 10-02 that warning was sent and was the wrong call.
- **After the run: look for one on purpose, as a sign he felt good.** Athlete: *"You should
  specifically look for fast finishes proactively as a sign that I felt good."* Pull the last
  manual lap or the last ~20min, and report it in the debrief alongside RPE and soreness.
- **It's also a free read on the Zone 1 margin.** On 10-02 the last 2.55 km went at 6:33/km, HR avg
  141, after 3h10 and a hard ride that morning, and DFA a1 stayed above 0.75 until the final kick.
  **A fast finish that stays in Zone 1 is good news that changes nothing** — he doesn't run the race
  faster (athlete, 2026-10-01).
- **The one time it means something else:** a fast finish *missing* from a long run he'd normally
  finish strong on. Note it next to the soreness and RPE; don't conclude from one.

## Footwear — the Mont Blanc runs small

### TWO SHOE REGIMES FROM 2027 (athlete, 2026-12-22)

***"I'm going to be racing in a plated road shoe this year for the 10k and 5k efforts, and ghost
train 2027 will be in the mont Blanc carbon primarily."***

| what | shoe |
|---|---|
| **Road races — the 5k and 10k efforts**, incl. the New Castle 10k in April | **a plated road shoe. HE DOES NOT OWN ONE YET** (2026-12-22) |
| **Ghost Train 2027 and the ultra-specific long work** | **Altra Mont Blanc Carbon**, primarily |

**Why this is at the top of the section rather than in a log entry:** it decides which shoe a
session's pace targets describe, and `AGENTS.md`'s read order sends every authoring session to this
file before it writes anything. **A session planning the VO2 cycle needs it; nobody will read
`log/2026-12-22.md`.**

**The consequence for `athlete/zones.yml`: every pace anchor in it is an UNPLATED Lone Peak 9
number.** The 2026-08-23 5k TT that produced the 5:09/km anchor was run in the Lone Peak
(athlete-confirmed 2026-12-22), and `threshold: 5:25` descends from it. **A plated road shoe will
run faster than those numbers at the same effort, and that is a footwear change rather than a
fitness change.** The 2027-01-02 TT is what re-anchors `zones.yml`; whatever shoe it is run in is
the shoe its paces then describe.

### The rotation (recorded 2026-08-15 — none of this was in the repo before)

| shoe | size | use |
|---|---|---|
| Altra **Lone Peak 9** ×3 | 9.5 | trail. Correct fit; the fit reference. **Three pairs** (athlete-confirmed 2026-09-07) — enough to stage one in each drop bag with a spare at home |
| Altra **Mont Blanc Carbon** | 9.5 | RETIRED for distance — too narrow |
| Altra **Mont Blanc Carbon** | **10** | trail, race candidate |
| Altra **Experience Flow 2** | **10** | road, medium-high cushion |
| Altra **Escalante** | 9.5 | road |

**The toe-sock experiment, recorded 2026-09-13 — it is referenced elsewhere in this file and its
outcome was never written down.** *"Toe socks are right out. The increased volume made my good
fitting shoes cause blisters on my big toes."* **Toe socks are ruled out for this athlete**, and
the reason generalises: **volume in the toe box is his constraint**, so anything that adds material
between the toes makes a correctly-sized shoe behave like an undersized one.

Note he runs **9.5 in the Lone Peak and Escalante but 10 in the Experience Flow** — size varies
by model, so "size 10" was never inherently too big. That mattered on 2026-08-15 when a size-up
hypothesis for a blister was raised and then ruled out: the 08-12 threshold session was 14min of
fast running in the size 10 Experience Flow with normal Balega socks and produced nothing.

### Socks — Balega Enduro Quarter is the race sock (2026-10-03)

**First run in them: lap sim 2, 2026-10-02, 24 km in the Mont Blanc 10.** Athlete: *felt the same as
his usual Balegas, but less chafing at the top of the shoe and kept dirt out of the sock better.*
The higher cuff is what does both. **Race sock unless something changes.** Toe-box volume is his
constraint (it ruled out toe socks), and 24 km in the Mont Blanc 10 showed no sign of it.

### WHY the Mont Blanc — the thing this section never recorded

Everything below documents what has gone WRONG with this shoe. It never stated what it is FOR,
and on 2026-08-15 that gap caused an LLM session to twice recommend abandoning it. **Record the
purpose of kit next to its problems, or the next reader sees only cost.**

**The carbon plate and thicker foam are a deliberate play for less trail feel and less soreness
after distance**, and measured against that it is working:

- **Zero general foot soreness after 23.5km** on 2026-08-15. Athlete: *"that would be unthinkable
  in the Lone Peak."*
- **Zero toe-joint pain** — the 9.5's reliable signature, absent in the 10.
- Less general leg soreness than the Lone Peak produces by 20km.

Feet are the primary attrition mechanism in a 30-hour race — `races/2026-10-17-ghost-train/race.md`
makes "feet: hot spots vs actual damage" one of six go/no-go criteria at every crew stop. A shoe
that eliminates foot soreness at 23.5km is winning the axis that decides the race, and losing one
that tape and sock choice can fix. **"Correct fit" (Lone Peak) and "right for the job" are
different axes and this file used to conflate them.**

The Lone Peak's role is therefore the **backup in the start/finish crew bag** — the shoe to
switch into if the Mont Blanc's toe box goes wrong, or late when feet swell — not the standard
the Mont Blanc must justify itself against. Race-day swap logic: stay in the Mont Blancs while
the feet are quiet, swap on the toe box talking or visible swelling, NOT at a scheduled lap.
~~Rehearse the swap at the Big Day, which already has three crew stops.~~ **Superseded
2026-09-07.** The Big Day was never run (`log/2026-09-05.md`); the swap is unrehearsed, and the
next opportunity is lap sim 1 on 2026-09-19. The race is now **uncrewed** — see § Crewing above —
so "crew stops" here means a self-serve drop bag; three pairs of Lone Peak 9.5 make staging one
at each bag straightforward.

**Altra Lone Peak 9, size 9.5 — correct fit.** The reference shoe.

**Altra Mont Blanc Carbon, size 9.5 — TOO SMALL for long distance.** Same nominal size, noticeably
narrower last. The 2026-08-02 30k in these produced blisters on both 2nd toes (where they meet the
tip of the 3rd toes) and, the following day, soreness in the toe joints nearest the ankle.

**One mechanism explains both: compression.** The athlete's own description — "felt like my foot had
been crushed together from the narrow last" — accounts for the blisters at the toe contact points
and the joint soreness together. His call, and it is the right one: **not an injury, just soreness**,
and a signal about distance rather than a health flag. Recorded here rather than under Injuries for
exactly that reason.

**The actionable constraint: don't run 30K+ in the Mont Blanc at 9.5.** Shorter runs are fine.

**Sizing up to 10** to see whether that removes the limit.

**Checkpoint 1 PASSED — morning-after verdict, 2026-08-10.** Blisters not worse, and zero
toe-joint pain after 14.2km — the joint symptom the 9.5s produced reliably is absent in the 10s.
The compression hypothesis holds. Next checkpoint: a ~30km run (Saturday 08-15 is the natural
slot), the distance class that broke the 9.5s. Until then the 10s are cleared to ~15km.

**First test of the 10s — 2026-08-09, 14.2km: mixed at the time, resolved by the morning.** Running feel: great,
athlete's word. But hotspots developed, and the still-healing 08-02 blisters (both 2nd toes) felt
"like they might become a problem" by the end. Next-morning foot state decides. If the blisters
reopen at 14km in the bigger size, the fit hypothesis weakens and the shoe — not the size — becomes
the suspect for long distance. If compression is the whole story — and
it fits the evidence cleanly — a size up should fix both symptoms.

**ONE INCIDENT, NOT A RECURRING PROBLEM — athlete correction 2026-08-12.** This matters enough to
state before any of the detail below. The blisters are a **single event on 2026-08-02, in the
9.5s, that has not finished resolving.** They are not a pattern, not a chronic issue, and — most
importantly — **the size 10s have never produced a blister.** An earlier version of this section
was drifting toward treating friction as a standing characteristic of this athlete and toward
prescribing sock and taping interventions off n=1. That is the same over-generalisation the
run/walk rule got corrected for: an observation promoted to a constraint by being written down.
Do not do it here. Until a SECOND blistering event occurs, in the 10s, there is no pattern to
manage and no kit change to justify.

**Healing rate — added 2026-08-12.** Still present at **day 10-11**: tiny, painless, improving
slowly. A normal blister closes in 3-7 days. The likeliest explanation is not slow healing but
**continuous re-irritation** — since 08-02 they have absorbed 14.2km, 10.1km and a 7x2min
threshold session, with never more than a single rest day in a row. Read a lingering blister as a
question about what it has been asked to absorb since, not about the skin. This is an observation
about *this* blister, not a standing rule.

> ## ✅ RESOLVED 2026-09-06 — checkpoint 2 passed. Read this box before the section below.
>
> The test specified below was **not** delivered by 08-15, which was run in toe socks — the one
> kit change this protocol forbids — and blistered at the callus margins. It was delivered
> instead by an unplanned **30.08km on 2026-09-06** (`log/2026-09-06.md`), which met every
> condition set out here: Mont Blanc **10**, ~30km, **Balega Hidden Comfort rather than toe
> socks**, no tape, Aquaphor between the toes, run to race strategy on the race course.
>
> **Result: no blisters, no hotspots — neither mechanism recurred.** The "new blister in a new
> location" signal named below did not fire.
>
> **The 10s now have one clean pass in the ~30km class**, at race-representative pace. This
> establishes checkpoint 2, not the race: 30km is 19% of 160km, feet swell over 20+ hours, and
> the callus-margin mechanism needs accumulated shear. **Lap sim 1 (2026-09-19) is the next
> session long enough to move it.**
>
> Two variables separate 08-15 from 09-06 — toe socks out, lubricant in — alongside far less fast
> running, so which change did the work is not isolated. It does not need to be: the working
> combination is known and free to repeat.
>
> The section below is kept as written because it is the protocol that was finally followed, and
> the reason the result is trustworthy.

**What Saturday actually tests.** Checkpoint 2, the ~30km class that broke the 9.5s. The residual
blister is a leftover from a **retired shoe**, so it is a confound to note rather than the subject
of the test:

- The clean question is "does the Mont Blanc 10 carry 30km" — and the 10s have a perfect record
  so far (checkpoint 1 passed, zero toe-joint pain, no new blistering).
- If the old blisters worsen, that reads as "30km on a 13-day-old unhealed spot," which is NOT
  the same finding as "the Mont Blanc 10 fails at 30km." Keep the two separate in the log.
- A NEW blister, in a new location, would be the real signal.

**Run Saturday in the 10s with nothing new.** Deferring costs more than it saves — block weeks 11
and 12 are travel weeks whose longest runs are 120min and 94min, so the next 30km+ opportunity
after 08-15 is the Big Day itself (09-05, a 50k on course), the worst possible place to discover a
shoe fails. Lubricant between the toes is fine if wanted: it adds no bulk and costs nothing to be
wrong about. **Do not add toe socks, tape or any other kit change for this run** — tape in
particular adds bulk to a toe box whose failure mode was compression, and changing two variables
at once on the one 30km slot available would waste the test. Kit changes belong to the block-week-16
decision, informed by data, not ahead of it.

**The fallback is already in hand:** the Lone Peak 9.5 is the reference shoe with correct fit, so
a Saturday failure costs a shoe choice, not the block.

### TWO blister mechanisms, not one — separated 2026-08-15

These had been getting conflated. They are different problems with different fixes:

| | location | skin | mechanism |
|---|---|---|---|
| **08-02**, Mont Blanc **9.5** | both 2nd toes, at 3rd toe contact | clean | **compression** — narrow last, toe-on-toe |
| **08-15**, Mont Blanc **10** | outer edge, both big toes | **at a callus margin** | **shear at a stiffness discontinuity** |
| **09-06**, Mont Blanc **10**, 30.08km | **none** | — | **neither mechanism fired.** Balega Hidden Comfort + Aquaphor between the toes, no toe socks, race-strategy pace |

**The compression problem was actually fixed by sizing up.** 23.5km including 24min at
5:15-5:32/km in the 10s and the 2nd-toe blisters did not recur.

**CALLUSES ARE THE UNDERLYING SUBSTRATE, and they are not armour.** The 08-15 blisters formed
directly above well-developed calluses extending up from the underside of the big toes. Blisters
form at the MARGIN of a callus, never on it: the callus is stiff and inelastic, the skin beside
it is not, and shear concentrates at the boundary. The 08-02 blisters were on clean skin —
athlete-confirmed — which is what separates the two mechanisms.

So the 08-15 blister is a **skin** problem that any shoe would eventually find, not a shoe
problem. Toe socks and 5:15/km pace supplied the shear; the callus decided it blistered rather
than merely complained. Every callus edge on his feet is a blister waiting for enough shear, and
a 160km race supplies plenty.

**CURRENT ROUTINE (athlete-confirmed 2026-09-08):** light sanding of the calluses, plus **Dr
Scholl's Ultra Exfoliating Foot Lotion** — a urea product, which is keratolytic at high
concentration and a humectant at low, so it does callus reduction and pliability together. This
matches the prescription below.

**One caution: that is two mechanisms at once**, mechanical and chemical, against a prescription
whose whole point is *gradual*. Doubling up is the easy way to overshoot without noticing. If the
skin turns tender or pink rather than simply thinner, back off the sanding and let the lotion work
alone. **The two halves separate on 10-03:** stop the aggressive work two weeks out, keep
moisturising through race week. Pliable skin on race day, not recently-sanded skin.

**Highest-value foot work available, and it is free:** reduce the calluses gradually — light
filing or pumice after showers, a little at a time over weeks, never one aggressive session
(freshly thinned skin is worse than the callus). Keep the skin pliable with a urea-based cream so
it deforms with the surrounding tissue instead of tearing at the seam. Start now; stop aggressive
work ~2 weeks out from the race. This outranks the shoe decision.

**Do not wear toe socks in the Mont Blancs.** Toe socks add width between every toe, and in a last
whose known defect is narrowness that pushes the outer toes into the shoe walls. Secondary to the
callus work now, but free to obey.

### Toenails — a standing baseline, NOT a fit signal (recorded 2026-09-07)

**His big-toe nails are sore past ~20km, in any shoe, and always have been.** Athlete's own
words: *"the nail pain is something that I have always experienced. It's not my toenails hitting
shoe ... my big toe always feels sore in the toenail no matter what,"* and *"the only variable is
distance. Once I go above 20k I get some nail pain."*

- **The nail is not striking the toe box.** He has investigated that specifically and ruled it
  out. The pressure is on the nail bed **from beneath**.
- **It varies with distance, not with footwear**, so it carries **no information about fit** and
  must not be read as one. Every long run in this file is over 20km, so nail soreness is expected
  on all of them — a signal that fires on every row cannot separate the rows. A session in
  2026-09 read it as a too-small-shoe signal and had to withdraw that.
- **His nails are already bruised** from previous Lone Peak runs, and he regards losing toenails
  as routine for him. He starts the race with damaged nails; that is the baseline, not a change.
- **NOT a go/no-go criterion.** `races/2026-10-17-ghost-train/race.md` makes "feet: hot spots vs actual
  damage" a stop check. **Big-toe nail soreness is neither** — he crosses 20km inside lap 1 of 7
  and spends ~80km above onset at the A-goal, so treating it as a stop signal would burn time and
  possibly a needless shoe change on something that was always going to appear.
- **Unknown and worth more than anything else here:** whether it plateaus past 20km or scales
  with distance. At 30km he called it *"a little."* The unasked data point is his 50k on this
  course three years ago, and whether he lost the nail then.
- **Do not attempt a large stride change before this race.** He has proposed one, and the
  mechanism reasoning is sound — plantar loading through the hallux is what stride governs. The
  objection is timing: six weeks out, with an active ITB and a history of tissue limiters, a gait
  overhaul redistributes load onto achilles, plantar fascia and calf during taper, with the payoff
  arriving long after October. **The small, already-proven version is the cadence lever below**
  (raise 5-10%), which shortens stride without rebuilding anything. The gait project is a good
  off-season question.

### Blister kit (recorded 2026-09-08)

**Leukotape P ordered 2026-09-08 — one roll per drop bag**, start/finish and the 7.5mi
turnaround, so a foot problem can be dealt with at whichever stop it surfaces at rather than
carried to the next one. Rigid zinc-oxide strapping tape — the right class for this,
because a blister is a shear injury and the tape's job is to take the shear instead of the skin.
Elastic tape (kinesiology tape, RockTape) is the wrong tool: it stretches with the skin and
transmits the shear straight through, and its adhesive lifts once a foot is properly wet.

**Tape alone is not a kit.** Four things complete it, and one of them is not optional for him:

| item | why |
|---|---|
| **Alcohol wipes** | **The critical one.** He lubes between every toe with Aquaphor, and tape will not stick to a lubed foot. Skipping the degrease is the usual reason tape fails. **Ordered 2026-09-08: MagiCare 75% alcohol sanitizing wipes** — see the caveat below |
| **25G × 1" beveled needles, luer hub, sterile, individually wrapped** (athlete, 2026-09-08) | Draining. 4-5 per bag out of a 100-pack. Athlete-confirmed **sterile and beveled** — the two things that matter, since industrial dispensing needles are often neither. The luer hub is a better grip than a bare lancet when wearing gloves. **Lancets considered and declined — athlete preference.** Only 1-2mm of the inch is used |
| Small scissors | Cut to shape — pre-cut strips at home, for cold hands at 03:00 |
| **Non-adherent pads** (Telfa-type), 2 per bag | **Only for a deroofed blister** — they exist so the dressing does not bond to raw dermis and tear it off on removal. Ordinary gauze sticks to a weeping wound. Unused in branches 1-3, where tape goes straight on skin. Second job: the dry-wipe for bulk grease |
| **Skin-Tac wipes** | Tackifier — makes tape grab skin that is not perfectly clean. See the degreasing note below |
| **Gloves, individually wrapped** (athlete, 2026-09-08) | **Use nitrile, not latex — petrolatum degrades latex.** Their real job is not hygiene but breaking the re-contamination loop: bare fingers carrying Aquaphor will re-grease a toe that was just degreased, defeating the whole sequence. Also correct for anything involving a needle and broken skin when uncrewed with nowhere to wash. Slightly oversized goes on far easier over damp hands at 03:00 |
| **Small ziplock** | Trash pocket for used gloves and wipes — he is standing at his own drop bag, not an aid-station table |

**Skin-Tac chosen over tincture of benzoin (2026-09-08), on format.** Both are tackifiers. Benzoin
is slightly stickier under extreme sweat but is more irritating, smells, and is a mess in a bag
being rummaged in the dark. Skin-Tac comes in individually foil-wrapped wipes: no leak, single-use,
workable with cold hands at 03:00.

**Use, in one decision with four branches:**

1. **Hot spot, no fluid** — dry, wipe with alcohol, tape smooth, change the sock if wet. **This is
   the branch that matters**; a two-minute fix at 40km is a blister at 55km.
2. **Blister, roof intact, small, painless** — leave it, tape over to stop it spreading. Intact
   skin is the best dressing available.

**Needle handling, and it matters more because the needles do not self-retract.** Puncture at the
**base/edge**, never the centre; **two or three small holes rather than one**, since a single hole
reseals and refills; press the fluid out with a non-adherent pad; **do not deroof it**. One needle
per blister — reusing across sites is how an infection moves from one toe to another.

**Re-cap before it goes in the ziplock, and re-cap ONE-HANDED.** Lay the cap on a flat surface,
slide the needle in horizontally, tip up to seat it. **Never hold the cap in the other hand and
push the needle into it** — that is the classic needlestick, and he will be doing this tired, in
the dark, uncrewed.

**Do not drain anything that looks infected** — spreading redness, red streaking, pus, heat. That
is a stop-and-get-help situation, not a tape-over-it one.
3. **Blister, painful or large or still being loaded** — drain but **keep the roof on**: alcohol,
   pierce at the *edge*, press out, leave the flap, tape over. The roof is sterile cover and hurts
   far less than raw dermis.
4. **Already torn** — clean, antiseptic, non-stick gauze, tape. This is the race-ending one, which
   is the whole argument for fixing branch 1 promptly.

**Technique that decides whether any of it works:** clean, dry, degreased skin, **no wrinkles**. A
wrinkle in the tape is a new pressure point — it makes things worse, not better.

**Degreasing Aquaphor is harder than it looks, and worth testing rather than assuming.** Aquaphor
is petrolatum-based — a nonpolar hydrocarbon — and alcohol is a polar solvent, so it lifts
petrolatum only moderately well. 75% alcohol is a quarter water, which cuts the solvent action
further. Two things follow:

1. **Dry-wipe the bulk off first**, then alcohol, then **let it flash off completely**. Tape on
   damp skin does not stick. The two-step is what makes one wipe plausible; alcohol alone on a
   greasy toe is not.
2. **Check the wipes for emollients.** Hand-sanitiser wipes commonly carry glycerin or aloe as
   skin conditioners, which leave their own film and defeat the purpose — degreasing and
   re-greasing in one motion. If the ingredient list has them, **plain 70% isopropyl prep pads**
   (the medical kind, alcohol and nothing else) are the purpose-built tool and cost almost
   nothing. *Not verified for the specific product ordered — the ingredient list is the check.*

3. **Carry a tackifier and stop fighting for a clean foot.** Chemically, surfactant lifts
   petrolatum better than alcohol does and 91% IPA beats 75% — but none of it produces a properly
   clean foot in a parking lot at 03:00. **Skin-Tac makes the tape grab anyway**, which solves the
   real problem rather than the chemistry problem.

**Sequence: dry wipe → alcohol pad → Skin-Tac → tape.** The tackifier is an addition to the
degrease, never a replacement — Skin-Tac over Aquaphor still fails.

**Removal caution:** more adhesion means more force coming off, and feet after a hundred-miler are
macerated. Pull slowly, wet the tape if stubborn, do not rip. Well-stuck Leukotape can take soft
skin with it.

### The better move: pre-tape the known sites before the start

**This sidesteps the degreasing problem entirely for everything predictable.** Tape the two sites
he has actually blistered — big-toe callus margins and 2nd toes — at home, on clean dry skin,
unhurried, before the race. Then lube *around* the tape rather than under it. The mid-race kit
becomes a surprises-only kit.

**~~2026-09-12 is the slot.~~ — THE SLOT CAME AND WENT WITH NOTHING TO TAPE (2026-09-13).** He ran
50.31 km with zero foot checks, zero sock changes and no blister; the one hot spot arrived at
~45.8 km and he pushed through it to finish. **A field test of the tape stack cannot be scheduled,
because it depends on a hot spot appearing.**

**His replacement is better than the test it replaces (athlete, 2026-09-13):** *"I'm probably
better off taping that spot by using Aquaphor then using my field kit to clean and tape before I
start a long run just to try the kit and my taping job."*

**Manufacture the conditions instead of waiting for them.** Deliberately lube the site, then run
the full field sequence on it — dry wipe, alcohol, flash off, Skin-Tac, Leukotape — and then run a
long session on the result. **That tests four things a mid-run application never could:**

1. **Whether the degreasing actually works** on a genuinely Aquaphor'd foot — the open question.
2. **Whether his taping technique is any good**, judged unhurried and in daylight rather than at
   03:00.
3. **Whether it HOLDS for hours under load.** A field application at 40 km only proves it stuck at
   40 km.
4. **Whether the tape causes its own problem** — this section's own warning is that tape adds bulk
   to a toe box whose failure mode was compression, and **that can only be answered by running on
   it.**

**The site, located 2026-09-13: the side of the SECOND TOE facing the big toe. Right more
pronounced, left also present — BILATERAL.**

**By this file's own standing rule that points at fit:** *"bilateral and specific points at fit;
unilateral points at gait, camber, or a lacing/sock issue."*

**~~And it is a known site, not a new one — the 2nd toe is already on the pre-tape list, and this is
the Mont Blanc's narrow last reappearing at distance.~~ — WRONG, corrected by the athlete
2026-09-13.** *"This is a different place than the previous 2nd toe issue. The previous 2nd toe
issue was due to the too-small Mont Blancs."*

**Two different problems on the same toe were conflated.** The old one was the **9.5 being too
small**, at a different location, and it is why that size is retired. **This is a NEW site, in a
shoe that fits**, appearing only past 45 km.

**That makes foot swelling the leading explanation, and it should have been the first one.** Feet
swell substantially over seven hours; **a shoe that fits at 0 km is tighter at 46 km.** It accounts
for everything the narrow-last story did not:

- **why it appears only past 45 km** — swelling is cumulative
- **why it is bilateral** — both feet swell
- **why it is interdigital** — swelling presses the toes together
- **why 30 km never produced it**

**Bilateral still points at fit rather than gait**, but "fit" here does not mean *too small*. It
means **fit changes with distance**, which is a different problem with a different set of fixes.

**Aquaphor alone is not enough past that distance.** He already lubes between every toe, that site
included, and it still went at 45.8 km.

### The planned shoe change may already be the fix — and should probably move earlier

**`races/2026-10-17-ghost-train/race.md` already schedules Mont Blanc Carbon 10 → Lone Peak 9.5 around
lap 3-4.** The Lone Peak is this athlete's **correct-fit reference** and has a **wider toe box** than
the Mont Blanc.

**Lap 3-4 is ~48-72 km. Onset is ~46 km.** The swap currently lands at or just after the problem
starts. **Moving it to the end of lap 2 (~48 km) puts a wider toe box on a swelling foot at the
moment the swelling starts to matter** — a change to a plan that already exists, costing nothing,
addressing the mechanism rather than taping over it.

**This is the first candidate to try, ahead of both tape and toe socks**, because it requires no new
kit and no new technique.

### ⚠ The tape plan's own warning bites hardest at exactly this site

**Between the big and second toe is the tightest real estate in the shoe**, and taping there adds
bulk at the one place with least room — in a toe box whose failure mode is compression. **The
generic warning above becomes specific and sharp here.**

**Toe socks are the purpose-built alternative and he already owns them.** § Footwear records *"the
toe sock run"* in the size-10 Mont Blanc. They put fabric between the toes by design rather than
relying on lube, and they distribute material rather than concentrating it on one taped digit.

### The candidates collapse to one, and the logic is clean

**~~Toe socks — owned, already run in, purpose-built for interdigital shear.~~ — RULED OUT BY TEST,
athlete 2026-09-13:** *"Toe socks are right out. The increased volume made my good fitting shoes
cause blisters on my big toes."*

**That is a direct test of the volume hypothesis, and it failed.** Fabric between the toes made
shoes that FIT produce blisters. **Volume in the toe box is the constraint**, and the toe sock is
the cleanest possible demonstration of it.

| candidate | how it works | verdict |
|---|---|---|
| Toe socks | **adds volume** | **tested — caused blisters in well-fitting shoes** |
| Tape at the medial 2nd toe | **adds volume** | same mechanism, worse odds, and into the tightest space in the shoe |
| **Lone Peak at end of lap 2** | **gives more room** | **the only candidate that subtracts** |

**Two of the three fixes attacked the problem by putting more material into the space that IS the
problem.** Only the shoe swap works by enlarging the space — and it is also the only one that is
free and already in the plan.

> **STANDING RULE: on a swelling foot, the fix comes from more room, never more material.**

**The tape kit is not obsolete** — it remains the right answer for a hot spot that has already
appeared somewhere it can be taped without crowding, and for the four-branch blister protocol
above. **It is specifically the medial-2nd-toe site where taping is contraindicated**, because
that is where a swelling foot has least room.

### If tape at all: tape it INTO the Lone Peak at the swap, never into the Mont Blanc before it

Athlete asked (2026-09-13) about taping the 2nd toes **at the start of lap 2 or at the lap-2
turnaround** — i.e. pre-emptively, before the ~45.8 km onset.

**Pre-emptive taping into the Mont Blanc fights the mechanism.** It adds volume to a toe box that
is already tightening, during the swelling phase, at the exact site where swelling is the problem.
**The toe-sock result predicts that brings onset forward, not back.**

| when | what it costs |
|---|---|
| lap 2 start, ~24 km | 22 km of added volume before the problem even exists |
| lap 2 turnaround, ~36 km | 10 km of the same, still in the tight shoe |
| **end of lap 2, ~48 km — the swap** | **shoe is off anyway, foot accessible, and a WIDER shoe is going on** |

**The swap is the one moment in the race when taping that site does not cost room.** The Lone Peak
can accommodate ~0.3 mm of Leukotape in a way the Mont Blanc at 46 km cannot.

### 10-03: run it as a bilateral A/B — the problem is symmetric, so the test is free

**10-03 is the last long session. There is no second chance**, and the block cannot afford a
session that answers only one question.

**Tape the RIGHT at the swap. Leave the LEFT bare.** Same shoe change, same socks, same lube, same
everything — one variable, two feet.

| outcome | reading |
|---|---|
| both clean | the swap did it; tape is unnecessary |
| taped right clean, left not | tape helps |
| **left clean, taped right not** | **tape hurt — the volume prediction, confirmed** |
| both bad | the swap is insufficient and tape did not rescue it |

**Tape the worse side deliberately.** Right was more pronounced on 09-12, so if tape can hold the
bad foot while the untaped good foot stays clean anyway, it is adding nothing.

**The five-minute test that settles the degreasing question:** Aquaphor on a toe, one wipe, tape
over it, see whether it holds. Kitchen, tonight — worth more than any reasoning here.

**Caveat specific to this athlete, and it is in tension with the rest of this section:** the note
above warns that *"tape in particular adds bulk to a toe box whose failure mode was compression."*
His blister sites are the toes, inside a known-narrow last, and 08-02 failed by compression. **If
he intends to tape toes on race day, test it on a long run first** rather than discovering the
trade-off at hour 6.

**And the kit is the fallback, not the plan.** The callus reduction described above is the
prevention. **Athlete-confirmed 2026-09-08: it started a while back and is ongoing.** It had never
been written into `log/`, and a 2026-09-08 note here wrongly read that absence as the work not
happening — corrected. Nothing in the log is evidence about anything the log was never asked to
record. Aggressive work stops ~2 weeks out (**10-03**); light maintenance can continue past that.

Standing rule: log blistering by **location and symmetry**, not just presence. Bilateral and
specific points at fit; unilateral points at gait, camber, or a lacing/sock issue.

## Sauna — standard protocol (athlete-confirmed 2026-09-20)

**This is his established routine, not an experiment.** Recorded so sessions stop being read as
one-offs and so the dehydration window is never flagged as an error.

| order | | 2026-09-20's numbers |
|---|---|---|
| 1 | snack after exercise | 180 kcal |
| 2 | **sauna — no water during** | 25 min |
| 3 | **no water for 30 min after** | 30 min |
| 4 | saline water | **1/2 tsp table salt in 400 ml** |
| 5 | **plain water to thirst** | **~500 ml** |

**The fluid gap through the sauna and for 30 minutes after is deliberate.** Do not read it as a
missed drink or write it up as a hydration lapse.

**Both the dose and the whole-protocol concentration are ordinary.** Half a level teaspoon is
about 3 g NaCl, so roughly **1,180 mg sodium** — a normal single serving, about one LMNT stick.

| over | concentration | vs WHO ORS (~1,020 mg/L) |
|---|---|---|
| the 400 ml bolus alone | ~2,950 mg/L | 2.9x |
| **including the ~500 ml to thirst after it** | **~1,310 mg/L** | **1.3x** |

**Read the second row, not the first.** The salt goes down concentrated and is chased with plain
water inside the same window, so what the gut actually handles is close to an oral-rehydration
solution rather than triple one. An earlier version of this note quoted the 2,950 figure as if it
described the protocol; it describes one step of five.

**Sodium tolerance is high, and it is a different axis from sweat rate** — athlete-confirmed
2026-09-20: *"I tolerate sodium well in general."* The two get conflated and should not be:

| | what it sets |
|---|---|
| `sweat_rate: low-average` | **how much he NEEDS** — argues for the lower end of typical |
| `sodium_tolerance: high` | **how much he can TAKE without cost** — the ceiling, and it is high |

**But this is a RESTING tolerance, and it does not transfer to running** — athlete, 2026-09-20:
*"Granted I'm not exercising directly after that dose."* The bolus is taken sitting down, after the
session is over. Prolonged running cuts splanchnic perfusion and slows gastric emptying, which is
the mechanism behind the 09-12 failure in the first place, so a couch test at ~2,950 mg/L says
nothing about hour four.

| established | NOT established |
|---|---|
| sodium as such does not upset him | anything about concentration **under exercise** |
| ~1,180 mg in one sitting empties fine at rest | that he tolerates unusual concentrations — he does not hold one |

**What it does buy is a narrowing: sodium sensitivity is unlikely to be what failed at 32 km.**
That is worth having — it removes one candidate — but during exercise the concentration guidance in
`rules/fueling.md` stands unchanged: a zero-carb electrolyte tab at normal dilution in the flask,
not a bolus.

**Why the protocol is worth knowing rather than worth changing:** he runs this regularly and tolerates it,
which makes it a standing, free read on the system that has the block's open question against it —
the gut stopped emptying at ~32 km on 09-12, and taking water got hard from about 3h30.
`rules/fueling.md` § "Sodium and fluids" still carries a TODO for a specific mg/hr figure with
nothing measured behind it. **A repeated, tolerated, high-concentration sodium bolus is evidence
toward that TODO.** Nothing about the protocol needs adjusting.

## Working days — walking only happens on these

Meeting-time walking is done during work calls, so it lands on **working days only**: Mon–Fri,
minus paid holidays. The weekly target in each `endurance/*-meeting-walk-week.md` therefore divides
across ~5 days, not 7 — and across 4 in a week containing a holiday, which raises the per-day
requirement sharply. Block week 14 (Sep 7–13) contains **Labor Day, Mon 2026-09-07**: its 355min
target lands on four days, i.e. 89min/day rather than the 51min/day a 7-day split implies.

Paid holidays: New Year's Day, MLK Day, Presidents' Day, Good Friday, Memorial Day, Independence
Day, Labor Day, Thanksgiving, the Friday after Thanksgiving, Christmas.

**Observance rule (athlete-supplied):** a holiday falling on a weekend is observed on the **Friday
preceding that weekend**. This deliberately differs from the US federal convention, which shifts a
Sunday holiday forward to the Monday — don't "correct" it.

Implemented in `.claude/skills/daily-brief/scripts/brief_context.py` (`observed_holidays`,
`working_days`), including the movable-date computation for Good Friday.

## Injuries / constraints

### ITB, left — recurring, distance-dependent (first recorded 2026-08-15)

**Lateral left knee, side of the kneecap, "feels like tight IT band."** NOT patellofemoral —
the athlete was asked to distinguish and this is the ITB answer. Onset around 20-25km.

**It is recurring and it is not the shoes.** He has had the same thing in the Lone Peaks at
~25km in a 30k. On 2026-08-15 it arrived at ~20km — five kilometres early — and the likeliest
candidate is the 14 minutes at or above LTHR banked in the first 72 minutes of that run.
n >= 2, in two different shoes, so this meets the bar for a pattern that the 08-02 blisters
did not.

**It is UNILATERAL, which is the most informative thing about it.** This file's own standing
rule for blistering applies: bilateral points at equipment, unilateral points at gait, camber or
asymmetry. Left only, on flat trail, means something about him is asymmetric.

**The direct prehab lives in Lower B** — unilateral work, glute and hip stability; hip abductor
weakness is the classic ITBS driver. That does not override "Priority when time is short", but
it does change what Lower B is worth: it is no longer just accessory volume, it is the specific
countermeasure to the block's one recorded injury.

**Mid-run management** (established 2026-08-15, and it worked): raise cadence 5-10%, walk every
descent, stay off camber. Stop running the moment gait changes — compensation is how one sore
knee becomes a hip and an achilles.

#### ITB prehab — what he is doing, and the one thing to add (2026-10-01/02)

**Athlete-initiated, done 10-01 evening in place of the dropped Lower B:** 2x12 single-leg step-ups
(one foot two stairs higher, stand up, lower down), 2x12/side band clamshells, 2x12/side
rear-lateral leg raises.

**Well chosen, and the substitution was smart** — it delivered Lower B's stated prehab content
without the Nordic DOMS the day before a lap simulation.

**The gap: two of the three are non-weightbearing, and the ITB is only loaded in single-leg stance.**
The driver of ITBS is hip adduction plus internal rotation *during stance* — swing-side pelvic drop
with the stance knee falling medially. Clamshells build the muscle without training that task, which
is why their transfer to running is poor.

**And this athlete's own history says it is control under fatigue, not strength:** onset 20-25 km,
and five kilometres early on 08-15 after 14 minutes at or above LTHR in the first 72. **It holds for
twenty-odd kilometres and then fails.**

##### THE RESOLVED PROGRAMME (2026-10-02) — this is the list

| | exercise | dose | change from what he did on 10-01 |
|---|---|---|---|
| 1 | **Single-leg step-ups** (one foot two stairs higher) | 2x12/side | **slow the lowering to 3-4s** |
| 2 | **Band clamshells** | 2x12/side | unchanged |
| 3 | **Rear-lateral leg raises** | 2x12/side | unchanged |
| 4 | **Standing pelvic drop (hip hike)** — **NEW, the only addition** | 2x12/side | — |

**FREQUENCY: twice a week, Tue and Thu, ~15min.** Motor control responds to frequency more than
volume, and at 2x12 bodyweight these carry no recovery cost.

**The two halves want different frequencies, and this is worth exploiting:**

- **The pelvic drop is unloaded motor control and is essentially free — daily is fine and arguably
  better**, since distributed practice is how that skill improves. Clamshells and rear-lateral
  raises sit at the same end.
- **The step-ups are a loading exercise** (glute max), so 2-3x/week with recovery between. **Not
  daily.**

**TAPER — last full session Tue 10-13, four days out:**

| | |
|---|---|
| Tue 10-06, Thu 10-08 | full session |
| Fri 10-09 - Sun 10-11 | nothing extra (10-10 is the 110min GI long run) |
| **Tue 10-13** | **last full session** |
| Wed 10-15 | pelvic drop only, if he wants to keep touching it |
| **Fri 10-16, Sat 10-17** | **nothing** |

**⚠ THE REASON TO STOP THAT EARLY IS AN ASYMMETRY, NOT GENERIC CAUTION.** Prehab is not what protects
the ITB on race day — that is the mid-run management above (cadence +5-10%, walk every descent, stay
off camber) plus the fact that **the ITB was already silent through 50.31 km in one effort on
09-12**. **So stopping early costs approximately nothing, while stopping late risks arriving sore.**
Never trade a known risk for an unknown benefit inside the final week. **Skipping 10-13 altogether is
also fine** — it is scheduled because it is free, not because it matters.

**Mon 10-05 and Wed 10-07 are hip flexor bouts 2 and 3 and stay in their OWN sessions**: different
issue, different tissue, and stacking them makes it impossible to attribute anything that complains.
**Their placement needs no change** — bout 3 at ten days out is well inside the repeated-bout
effect's multi-week window (`strength/notes.md`).

**DO NOT ADD ANYTHING ELSE.** Not side planks, not monster walks, not more abduction volume. Fifteen
days buys motor control, not strength, and a longer list mostly raises the chance of arriving at the
race with something sore from prehab.

**~~Optional: turn some step-ups into eccentric step-downs.~~ — DROPPED 2026-10-02 on reflection.**
Slowing the lowering of the step-up delivers the same eccentric control with **no new movement
pattern and no DOMS risk this close to the race.** A brand-new exercise 15 days out is not worth it
for a small extra dose of knee-inward loading. *(Reworded 2026-10-03 — the original said "a bad
trade for a marginal increase in valgus moment," which is the jargon `AGENTS.md` rule 10 exists to
catch. "Valgus moment" is the force pulling the knee inward toward the midline while the foot stays
planted; that inward collapse is the ITB-irritating position, and a step-down deliberately loads it
so the hip has to fight it. Same meaning, plain words.)*

**⚠ AND THE WHOLE DEBATE WAS OVERTAKEN BY EVENTS ON 2026-10-03.** He ran downhill quad bouts with
his wife — **403 m of descent in 7.05 km, run deliberately at the collapse limit** — which is a far
bigger dose of knee-inward loading than any step-down would have delivered, 14 days out instead of
15 (`log/2026-10-03.md`). **The left ITB fired at 7 km and cleared afterwards.** So the caution above
is moot for that quality: the exposure happened, and the repeated-bout effect means it most likely
left him better protected rather than worse. **Do not re-litigate it, and do not add step-downs now
on the grounds that he tolerated the descents** — the taper schedule above still governs.

##### Why the pelvic drop is the one worth adding

**ADD ONE: the standing pelvic drop (hip hike).** Stand on one leg on a step with the other foot
free, let the FREE-side pelvis sink slowly, then lift it by driving the STANCE-side glute medius.
2x12-15/side, slow, unsupported if possible. **It is the most specific exercise available for his
mechanism** — weightbearing, and it *is* the stance-phase pelvic control task.

**Optional, as a modification rather than extra volume:** turn some step-ups into **eccentric
step-downs**, 3-4s controlling the descent, watching for medial knee drift. Larger valgus moment on
the loaded leg than the step-up.

**Do NOT drop the step-ups in favour of more abduction work.** Glute max also inserts into the ITB,
and a weak glute max lets TFL dominate — and TFL *tightens* the ITB. **That is general anatomy and it
is why the step-ups earn their place.**

**~~There is already a hint of TFL dominance on record: the hip flexor leg-drop landed "too much on
the outside," i.e. TFL taking a disproportionate share. Same structure, possibly the same cause.~~
— WITHDRAWN 2026-10-02.** Athlete: *"I'm gonna need some evidence before you treat that assertion as
fact."* **There is none.** The TFL attribution was itself an inference from the single word "outside"
(struck in `log/2026-09-24.md`), vastus lateralis explains the same report at least as well, and
**the ITB is LEFT only while the lateral DOMS was never assigned a side at all** — if it was
bilateral the link fails on this file's own standing rule that bilateral points at equipment and
unilateral points at the athlete.

**DISPROVEN, not merely unsupported, 2026-10-02.** Asked where the soreness was, he answered: *"Both
sides, starting around where the crease is on my leg and extending down the front of the leg maybe 5
inches."* **Bilateral and anterior.** Bilateral cannot explain a unilateral left injury, and anterior
is not TFL — TFL runs down the side of the hip into the ITB. **The bout landed on proximal rectus
femoris, the intended target** (`log/2026-09-24.md`).

**No TFL-dominance gait pattern is established for this athlete, and none should be asserted without
gait evidence.** DOMS location in an unfamiliar supine exercise says nothing about recruitment while
running.

##### TWO SEPARATE ISSUES — athlete's framing, 2026-10-02, and it is the correct one

**Athlete:** *"Note that these are two separate issues. I have it band pain and the soreness at the
front. Not necessarily soreness at the front causing it band pain. It's possible the front soreness
is showing a weak spot that could cause it band pain though."*

**Keep them separate in every file:**

| | **ITB pain** | **anterior hip flexor soreness** |
|---|---|---|
| what | injury, lateral left knee | DOMS from a novel eccentric bout |
| side | **left only** | **bilateral** |
| when | during running, onset 20-25 km | 24-48h after the bout, gone in 3-4 days |
| status | recurring, managed | expected response to a first exposure |

**His hypothesis, stated as his and NOT adopted as fact:** the anterior DOMS may mark the hip flexors
as an unaccustomed or weak link, and a weak link there *could* contribute to ITB pain. **The
plausible mechanism is recruitment under fatigue** — if iliopsoas and rectus femoris cannot carry
swing-phase hip flexion late in a long effort, TFL takes up more of the job, and TFL tightens the ITB.
**That is a hypothesis about fatigue, not about where DOMS landed**, which is exactly what makes it
better than the version struck above.

**One fact that supports taking it seriously:** both problems are distance-gated and both fail late —
ITB at 20-25 km, hip flexors at ~50 km (`log/2026-09-12.md`). **A shared theme of fatigue-resistance
in hip musculature is consistent with the pattern** without either causing the other.

**Two facts that argue against it being the main story:**

1. **THE ITB WENT SILENT BEFORE ANY HIP FLEXOR WORK EXISTED.** It murmured at ~50 km cumulative on
   09-07; on **09-12** he ran 50.31 km in one effort and it said nothing. **Eccentric bout 1 was
   09-22, ten days later.** So whatever improved the ITB was not hip flexor eccentric training —
   most likely the block's volume adaptation, or the mid-run management above.
2. **The sides do not match.** Bilateral hip flexors cannot by themselves explain a unilateral left
   ITB. **The hypothesis needs an additional left-specific asymmetry to do the real work** — and that
   asymmetry, which this file has flagged since 08-15 as *"something about him is asymmetric"*, is
   still the unexplained part.

**So: worth doing the prehab, not worth building a causal story on.** And **do not fold the two
issues back together in any future entry** — they have different sides, different timescales and
different triggers.

**TIMING, and it matters more than the exercise selection:**

| | |
|---|---|
| **not before 10-03** | new patterns mean DOMS in untested tissue before the last on-course rehearsal |
| **not 10-05 or 10-07** | hip flexor eccentric bouts 2 and 3 (`strength/notes.md`) |
| **realistically 10-06, 10-08** | low volume |

**⚠ AND THE HONEST FRAME: at 15 days out this changes nothing about the ITB's load tolerance.**
Strength adaptation does not happen inside a taper. Motor control does improve quickly and the work
is free, so it is worth doing — **but race-day protection is not coming from it.** It comes from the
mid-run management above, which is already established and already worked.

**The most reassuring fact available: the ITB was silent through the 50k.** It murmured at ~50 km
*cumulative* on 09-07; on 09-12 he covered 50.31 km in one effort and it said nothing, against a
documented 20-25 km onset (`log/2026-09-12.md`). **Do not let prehab enthusiasm obscure that the
trend is already good.**

None other recorded. Log anything that affects session selection here, and reference it from
`rules/progression.md`'s readiness ladder.

### If something actually hurts — DRAFT, needs athlete confirmation (raised 2026-08-13)

**The cut order does not govern pain.** `rules/strength-authoring.md`'s lifting-first rule answers
"what do I drop when time or recovery is short." That is a scarcity question. Pain is a different
category and the repo had no branch for it at all until the athlete asked — this section is the
gap he found, drafted for his confirmation rather than assumed.

**First, separate soreness from pain.** `rules/logging.md`'s scale already does this: 1-3 green
(and per the baseline note below, gastroc/soleus in that band is routine for him and means
nothing), 7+ red, 9-10 "sharp, localized, or getting worse day over day — this is an injury
signal, not soreness."

**If it is tendon pain — achilles being the realistic one here — the athlete's instinct is right
and it inverts the usual cut.** Cut the RUNNING and keep loading the tendon:

- Tendons remodel in response to load. Complete rest de-loads them, and pain typically returns on
  the return to running because nothing got stronger in the interim.
- Running is the provocation — impact plus the stretch-shortening cycle. Controlled calf work is
  not.
- So: drop or shorten the runs, keep the calf raises, and if anything bias them heavier and
  slower. Isometric holds are frequently useful early. **Lower B's single-leg calf raise stops
  being the thing to cut and becomes the thing to keep** — which is the one case where lifting
  outranks running, and it is a rehab decision, not a training-priority one.

**The exception that matters more than the rule: DO NOT load through suspected bone stress.**
This is the failure mode where "keep loading it" is actively dangerous, and this block is exposed
to it — `rules/progression.md` already names the walking ramp (180 -> 465 min/wk over nine weeks)
as the single most likely source of an overuse injury here. Rough triage, and it is triage, not
diagnosis:

| | tendon-like | bone-stress-like |
|---|---|---|
| morning | stiff, worst on first steps | not especially |
| during activity | **warms up and eases** | **worsens as you go** |
| location | along the tendon, diffuse | pinpoint on bone, tender to press |
| single-leg hop | uncomfortable | **sharply painful** |
| at rest / at night | quiet | aches |

Anything in the right-hand column: **stop, do not load, and get it imaged.** Running through a
bone stress reaction is how a season ends.

**This is training-practice guidance, not medical advice, and it is written by an LLM.** Pain that
is sharp, one-sided, worsening day over day, or still present after ~2 weeks of sensible
management belongs with a physio or sports doctor, not with this file. Record what they say here
and it becomes the constraint everything else is authored against.

**Baseline characteristic (2026-08-05):** gastroc/soleus soreness in the 1-3 (green) range is
routine for this athlete — "par for the course," his words, not a signal of anything going wrong.
`rules/logging.md`'s soreness scale is generic; read a green-band calf reading alone as noise, not
an early-warning sign. What would actually be new information: calf soreness reaching amber (4-6)
or higher, soreness anywhere else that isn't normally sore for him (arches/plantar in particular —
see the next paragraph for why that would be *very* informative), or a sharp/one-sided reading per
the scale's own anchors.

**Second baseline, 2026-10-02: HE DOES NOT GET ARCH OR PLANTAR SORENESS.** Athlete: *"I don't
typically have arch or plantar soreness, even after 6 or 7 hour hikes with real elevation and
rocky/uneven terrain. I'll be fine."*

**That is stronger evidence than the 50k**, because rocky uneven terrain with real climbing loads the
foot harder than a flat rail trail does, and it has never produced the symptom.

**Two consequences, and they pull in opposite directions — hold both:**

- **Stop pre-emptively warning about his feet.** No brief, session file or week note should raise
  arch/plantar risk as a thing to watch. It has never happened at distances and on terrain well past
  what Ghost Train asks. **Flagging it is the same mistake as flagging green-band calf soreness.**
- **But if he ever DOES report it, it is high-signal precisely because it never fires.** A symptom
  with no history appearing in the back half of a 30-hour race is new information, not noise. **Name
  it immediately if it comes from him.** Never raise it first.

**Blisters and hot spots are a SEPARATE question and are NOT retired by this.** Arch/plantar soreness
is an overuse-tissue signal; a hot spot is friction and moisture management. He had one at 45.8 km on
09-12 that never became a blister, with zero sock changes — good, and still a thing the race plan
manages deliberately. **Do not let "his feet are fine" collapse the two.**
