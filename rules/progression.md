# Progression — build the next week, deload, taper, autoregulate

## The time-budget check — run this first, every week

Sum `duration_s` across the week's `endurance/*.md` files, **excluding** any with
`concurrent: meetings`. Compare against `athlete/profile.md` → `time_budget.weekly_total_max_min`.
Also confirm no single session exceeds its per-session cap. **Do not check sessions against fixed
time-of-day slots** — scheduling is opportunistic (`athlete/profile.md`), and only the handful of
sessions carrying `time_critical:` have a real clock requirement.

**If the week busts the budget, cut in this order — never reorder it:**

1. Strength volume — drop a main lift's active tier from `!` on tier 1 down to tier 2 or 3 (see
   `rules/strength-authoring.md`), or drop the Upper B session entirely.
2. Doubles (meeting-time sessions are unaffected — they're not in this budget at all; this means
   the *running* doubles, the 40–50min pre-dawn/post-bedtime add-ons).
3. Easy-day volume (shorten Tuesday, Monday).
4. Wednesday's quality session (reduce volume, not intensity — keep the stimulus, cut the reps/sets).
5. The Saturday long run or Sunday back-to-back — **cut last**, and only ever shorten, never skip
   outright unless `log/` shows a real red flag (injury, illness).

## Readiness ladder — selects the strength tier and can downgrade a run

Check each morning against the day's plan, worst signal wins:

**Five of these six signals are now pulled automatically from Suunto wellness** rather than
hand-logged — sleep duration/quality, HRV, and resting HR all come from the nightly record, and
body-resource "balance" is sampled through the day. **Only soreness needs entering by hand**;
**`rules/logging.md` is where it goes**, along with the anchored 0–10 scale that keeps it
comparable across the block.

| Signal | Green | Amber | Red | Source |
|---|---|---|---|---|
| Sleep duration | ≥7h30 | 6–7h30 | <6h | Suunto `wellness_sleep` |
| Sleep quality / fragmentation | ≥0.75, one block | 0.55–0.75 | <0.55, **or broken into 3+ fragments** | Suunto |
| HRV (nightly avg RMSSD) | ≥80 | 60–80 | <60 | Suunto |
| Resting HR | ≤43 | 44–48 | ≥49 | Suunto |
| Body resources ("balance") | ≥0.70 | 0.40–0.70 | <0.40 | Suunto `wellness_recovery` |
| Soreness (0–10) | ≤3 | 4–6 | ≥7 | manual, `log/` |

### RPE trend was dropped from the ladder — athlete, 2026-12-29 (the 12-28 brief thread)

**It was the seventh row and it is gone.** The row read *"RPE trend (last 3 sessions) | on target |
+1 over plan | +2 or more"*, had been in the ladder since the initial commit on 2026-08-03, and was
never edited. **Removed at the athlete's own instruction**, chosen from a poll that also offered
narrowing the window or exempting explained sessions: *"Drop the row from the ladder entirely."*

**What forced the question.** 2026-12-22's threshold session rated **8 against a `tempo`'s expected
6** — the first +2 in the repo's history, and the only time the row ever scored anything but green
or `—`. [`log/2026-12-22.md`](../log/2026-12-22.md) had already established the cause: rep 1 was run
at GAP 5:14/km against a 5:25–5:35 band, with 24:18 in HR Z4/Z5. **He rated what he actually ran.**
Then a holiday week with one run in it held that single session inside a three-session window for
**six days and five rest days**, through [12-27](../log/2026-12-27.md) and
[12-28](../log/2026-12-28.md), both of which had to argue at length for not letting it set the day's
call. **Two consecutive mornings of overriding a row is the row being wrong, not the mornings.**

**Why dropping beats fixing, in his judgement and on the evidence.** The row measures a *decision* —
how hard he chose to run — and reports it as *state*. The five Suunto signals and soreness measure
state directly. On 12-27 every one of them disagreed with the red row, and the session immediately
after the 8 rated 3 against a 3 and averaged HR 134, below HR Z2's floor. **The row's one firing in
five months was a false positive.**

**RPE is still logged, still rated, and still checked — nothing about `rules/logging.md` changes.**
`rpe_0_10` stays required for every session, the anchored 0–10 scale and the
expected-RPE-by-session-type table stay exactly as they are, and **`scripts/verify_plan.py` still
warns on any session that comes in ≥2 over plan**, including the heat-aware version of that warning.
**What changed is only that an over-plan RPE no longer downgrades a day or drops a strength tier.**
It is a flag to read, not a verdict that acts on its own — which is what the 12-22 case needed and
is how `AGENTS.md`'s own verification section already describes it.

Baselines to compare against are in `athlete/zones.yml` → `baseline`. **Fragmentation matters as
much as duration** — the night of 2026-08-01 totalled 8h00 but arrived in seven separate pieces
with HRV suppressed to 49, and the 30k the next morning followed. Total hours alone would have
scored that night green.

- **Green** → run the day as planned; main lifts at tier 1.
- **Amber** → main lifts drop to tier 2; easy runs stay easy (don't let effort creep); Wednesday's
  workout can proceed but consider trimming volume, not intensity.
- **Red** → main lifts drop to tier 3 or skip entirely (accessory/core only, or nothing); downgrade
  Wednesday's workout to easy aerobic; a long run under red should shorten, not intensify. Log the
  reason in `log/YYYY-MM-DD.md` so the pattern is visible later.

## Weekly build / deload / mid-cycle-rest policy

Inherited from the Champion Plan mapping in `training/block.md`:

- Block week 14 is the block's **down/rest week** by design (Champion week 11, mid-cycle rest) —
  don't add volume back in during it even if the athlete feels strong; the adaptation happens on
  the down week, not despite it. **Week 9 was removed from this rule 2026-08-08**: it had been
  labeled a down week via the Champion mapping, but it directly follows a zero-running vacation
  week, so the label prescribed redundant rest — it is a re-entry week (`training/weeks/w09.md`),
  and the don't-add-volume prohibition never applied to it.
- Block week 11 is a **big-volume week** (Champion week 8) — the time-budget check matters most
  here; if it's tight, this is the week most likely to need a strength cut.
- Block week 13 is the **Big Day** — a moderately hard ~50k-effort long run with full race fueling,
  deliberately run to accumulate real fatigue. Do not schedule Wednesday's workout at full intensity
  that same week; let the Saturday effort be the week's single hard stimulus alongside it.
- Block weeks 18–19 are **taper** — volume drops (23km → 13km → race). **No night run in the
  taper (amended 2026-10-08, athlete's call — see `training/block.md` rule 11).** This used to
  require one in week 18 for circadian rehearsal; he does not need the practice and the sleep cost
  is real, which is the opposite of what a taper is for. Strength recedes in a specific shape
  (see `strength/notes.md` § Taper handling): week 16 — the peak *running* week — cuts Lower A to
  reduced volume, because lifting is first in the cut order exactly when running stress peaks;
  week 17 takes the one final full Lower A (the last squat day, ~2.5 weeks out); from week 18 it's
  Lower B/Upper B character only at reduced sets; race week (19) no lifting at all.

## Pace progression

`pace.easy_ceiling` (7:00) is anchored to the athlete's measured PRs, not to a plan schedule —
`athlete/zones.yml` documents how the Runna-seeded values (6:05 tightening toward 5:50) were
contradicted by his actual 5k/10k and rebuilt from them. **Never tighten the ceiling on a
calendar.** It moves only on the `pace_review` triggers in that file: a new PR, or real
long-effort data from the Big Day and the lap simulations. If those show easy pace has genuinely
improved, update `athlete/zones.yml` deliberately (with the evidence noted in its header); and if
the readiness ladder is running amber/red, don't tighten at all — the "get faster" goal is
subordinate to the time-budget and injury constraints, not the other way around.

### A fitness gain is banked as margin, never spent as race pace (added 2026-10-01)

**Training-pace ceilings and RACE pace are two different dials, and a gain in the first does not move
the second.** `pace.easy_ceiling` can tighten on the triggers above. **Ghost Train pace cannot, and
no evidence from a training session is a reason to raise it.**

The error this records: a 47min easy run came in at 6:11-6:15/km inside `ZS Z1`, and the session that
found it wrote that *"the race plan's pace assumptions need revisiting."* **Athlete, and he is
right:** *"I don't plan on running fast during the race. It's 100 miles, genius. That's going to
cause all kinds of other issues. GI and soft tissue, namely."*

**A higher aerobic threshold means the SAME ground speed sits at a LOWER relative intensity.** That
is the whole benefit, and it is protective:

- **Gut** — the harder he runs, the less blood the gut gets (splanchnic perfusion): working legs and
  cooling skin take a bigger share of what the heart pumps, and the arteries feeding the stomach and
  intestines close down. Less blood means slower emptying, and an emptying failure is already this block's top
  fuelling finding (`rules/fueling.md` § THE GASTRIC LIMIT). Lower relative intensity at the same
  pace defends the system that already broke.
- **Soft tissue** — 100 miles is a cumulative mechanical-load problem. Faster means more load per
  hour and per step, on hip flexors with a known onset (`log/2026-09-12.md`).

**So the useful measurement is never "how fast can he go at this effort." It is the GAP between race
pace and the `ZS Z1` ceiling** — headroom, which is good news that changes nothing about the plan.

**This is `AGENTS.md` invariant 5 and 6 in a different costume.** Those exist because Runna
prescribed marathon pace for a multi-hour ultra effort. **Rediscovering that mistake from the
athlete's own improving data is the easiest version of it to fall for**, because the data is real.
`athlete/profile.md`'s *"getting faster is a lever on hours-on-course"* means easy pace gets cheaper —
**not that the race gets run nearer the ceiling.** Do not quote it the other way round.

## Wednesday's session type

Wednesday's session type should follow the Champion progression across the block: hills → track/
speed intervals → uphill-treadmill threshold → pre-taper tune-up. Don't run the same Wednesday
format two blocks in a row without a reason.

## Walking ramp (meeting time)

### ⚠ READ THIS BEFORE QUOTING ANY WALKING NUMBER — the ramp cannot be measured (2026-10-02)

**Athlete:** *"There is more walking that happens that you don't see. It's not feasible for me to
start a session on my watch every time I go for a walk, so it's a guideline at best. I'm not hitting
240 per week but it's more than 40 minutes per week."*

**So `WALKING` activities from `workouts_list` are a FLOOR, not a total.** They catch the walks he
remembered to start a recording for. Errands, the school run on foot, moving around the house and
most meeting-time pacing are real time on feet and are simply absent.

**What breaks as a result:**

| | |
|---|---|
| **"he walked 35min last week"** | **wrong** — he *recorded* 35min, and walked more |
| **a ramp % derived from recorded walks** | **meaningless.** Both sides of the ratio are undercounts, by unknown and different amounts |
| **"he is behind pace, 0 of 120"** | **unsupported.** Say *"0 recorded"*, which is a statement about the watch |
| **"his feet are deconditioned to walking"** | **actively wrong**, and it produced bad advice on 2026-10-02 — a shorter walk was recommended on the grounds that two near-zero recorded weeks had detrained his feet. They had not |

**The cap below is still a sound principle and it is still worth honouring.** What it is not is a
number anyone can check. **Treat it as a guideline on deliberate walking volume** — the thing the
`endurance/*-meeting-walk-week.md` files plan and the thing he can choose — and never as a measured
constraint on total foot-time.

**`scripts/verify_plan.py` is unaffected** because its ramp check compares PLANNED week files against
each other, which is internally consistent. **The error is only ever made by hand, by pulling
`WALKING` activities and treating the sum as his walking.**

**What the data IS good for:** noticing a single very large recorded walk (a real spike, since he
would record a long deliberate one), and the arch/plantar signal below, which comes from him rather
than from the watch.

### The cap itself

Check every week: `sport: Walk` total vs. last week's total must not increase by more than
`athlete/profile.md` → `meeting_budget.walking.weekly_ramp_max_pct` (15%). ~~This is the most likely
source of an overuse injury in this entire plan~~ — **DEMOTED 2026-10-02, on two separate grounds:**
the walking plan was never a plan he was executing (see the note above and `training/block.md`
§ Meeting walking), and **he does not get the injury it defends against.** Athlete: *"I don't
typically have arch or plantar soreness, even after 6 or 7 hour hikes with real elevation and
rocky/uneven terrain."* Rocky uneven terrain with climbing loads the foot harder than this race does.
**The block's actual most likely overuse site is the hip flexors** — documented, recurring, and
distance-gated at ~50 km (`log/2026-09-12.md`). The general principle below still holds for anyone,
and a sudden jump from incidental walking to hours a day is still the mechanism it describes. If a week's
walking total would need to jump more than 15% to hit the target in `athlete/profile.md`, hold it at
the capped increase instead and let the peak arrive a week or two later than planned.

**During and just after a travel week with hiking** (`sport: Hike`, `concurrent: family`), check the
cap against *combined time-on-feet* (`sport: Walk` + `sport: Hike` that week), not the walking pool
in isolation. The injury mechanism the cap defends against is cumulative foot-time load, and hiking
loads the same tissues. A week that resumes meeting-walking at a higher figure than the *walking*
15%/week cap alone would allow is not a spike if a recent hiking week already delivered comparably
high or higher combined foot-time — the tissue has already demonstrated tolerance. Concretely: block
week 12's ~600min hiking week means block week 14's 355min pure-walking figure is a *drop* from
recent load, not a violation, even though it is +61% over week 13's 220min walking-only total. Only
throttle the walking figure in this situation if the combined-load read still shows a genuine spike.

## When `log/` should trigger a re-author, not just a note

- A missed or shortened long run → don't try to "make it up" the following week; re-derive that
  week's back-to-back and Wednesday session from where fitness actually is, not where the plan
  assumed it would be.
- Two consecutive amber/red readiness weeks → treat the next scheduled hard week as a down week
  instead, and push the Champion-week mapping out by the same amount (this shifts the taper start
  too — flag it explicitly if it does, since race day itself doesn't move).
- An unplanned group ride or eMTB spin → apply `training/block.md` § "Unplanned sessions" and adjust
  the rest of that week's plan immediately, not retroactively.
