# Suunto API fields — units and gotchas

Read this before interpreting any number from `mcp__suuntool__*`. The units are not what you'd
guess, and a wrong conversion produces a brief that is confidently, quietly wrong — the worst
possible failure for something whose whole job is to be trusted at 6am.

## The trap: heart rate is in Hz in some places and bpm in others

This is the single most expensive mistake available here.

| Source | Field | Unit | Convert |
|---|---|---|---|
| `wellness_sleep` | `hrAvg`, `hrMin` | **Hz** | `× 60` → bpm |
| `workouts_sml` summary | `HR.Avg`, `HR.Max`, `HR.Min` | **Hz** | `× 60` → bpm |
| `workouts_sml` header | `Personal.MaxHR`, `HrZones.Zone*LowerLimit` | **Hz** | `× 60` → bpm |
| `workouts_list` / `workouts_get` | `hrdata.avg`, `hrdata.max` | **bpm already** | none |

So `hrAvg: 0.7` is a resting heart rate of **42**, not 0.7. And `HrZones.Zone2LowerLimit: 2.284`
is **137 bpm**. If a number looks absurd, check which endpoint it came from before reporting it.

Sanity check against `athlete/zones.yml` → `baseline`: resting HR should land 38–43, sleep-average
HR 41–47. A converted value far outside that is a conversion error, not a physiological event.

## Everything else

| Field | Unit | Notes |
|---|---|---|
| `duration`, `deepSleepDuration` | seconds | `26311` = 7h18m |
| `avgHrv` | ms (RMSSD) | no conversion — compare directly to the ladder's ≥80 / 60–80 / <60 |
| `avgHrvSampleCount` | count | a low count means a short or fragmented night; the HRV figure is less trustworthy |
| `quality` | 0–1 | `0.85` = 85%. The ladder's thresholds are 0.75 / 0.55 |
| `maxSpo2` | 0–1 | `0.98` = 98% |
| `balance` (wellness_recovery) | 0–1 | body resources. Ladder: ≥0.70 green, 0.40–0.70 amber. **Worthless when sleep tracking is off — see below** |
| `stressState` | enum | low integers = calm. Not in the ladder; ignore unless something else is odd |
| `Temperature` (SML) | **Kelvin, and USELESS** | see below — never report it as ambient |
| `recoveryTime` | seconds | the watch's own prescription, e.g. `40380` = 11h13m. **Superlinear in session size — see below; never compare across session sizes as if it were linear** |
| `totalTime` | seconds | |
| `totalDistance` | metres | |

## Body resources is worthless when sleep tracking is off — and it does not tell you

**`balance` is derived from the overnight record. Turn sleep tracking off and it keeps reporting
numbers anyway.** They look like ordinary readings — a curve, a morning peak, a plausible decline —
and they are garbage.

**Check `wellness_sleep` first, every morning.** If the newest sleep record is not last night, the
day's `balance` numbers are unusable and **must not be scored on the ladder at all**. Not scored
low, not scored cautiously — not scored.

Real failure, 2026-09-17 to 2026-09-19. Sleep tracking was disabled on the watch for two nights.
`wellness_sleep` simply stopped returning new records, which was visible. `wellness_recovery` kept
streaming samples on schedule, which was not visible as a failure — and produced:

| night | what `balance` said | what actually happened |
|---|---|---|
| 09-17 → 09-18 | peak 0.81, a ~4h30 "calm" window | unknown; inferred as a ~5h night |
| 09-18 → 09-19 | **peak 0.34 — red on the ladder** | **the athlete slept well** |

The 09-19 brief scored that 0.34 as red, called the whole day red off it, and recommended cutting a
110min long run to 85min. **Both nights' readings were retracted.** The tell was there the whole
time: no sleep record for two nights running, while recovery samples arrived normally. Two symptoms,
one cause.

## `recoveryTime` is superlinear — do not read it as hours, or compare it naively

Three measured points from this athlete:

| session | moving | DFA TSS | `recoveryTime` |
|---|---|---|---|
| 2026-09-17 practice 5k | 43min | — | 13h12 |
| 2026-09-25 night long run | 4h00 | 211 | 30h42 |
| 2026-09-12 50k | 7h00 | 367 | **120h00** |

**1.7x the DFA load between the last two produced 3.9x the recovery figure.** A moderate session and
a long one are not two points on a line.

**A session's figure looks alarming only when compared against a much smaller one.** The 09-25 entry
first called 30h42 "the highest in the log and unexplained" on the strength of a single comparison
against the 5k — it was neither, and the 50k's 120 hours settled it in one call. **Before calling a
recoveryTime anomalous, pull a session of comparable size.**

**And 120 hours never meant five days off.** He did not take them and nothing suggested he should.

## Laps and guide steps ARE in the SML — in the Summary, not the samples

**Call `workouts_sml` with `include_summary: true`.** The laps come back as `Windows` entries under
`summary.Samples[].Attributes["suunto/sml"]`, each with a `Type` and a `TimeISO8601` that is the
**END** of that window:

| `Type` | what it is |
|---|---|
| `Lap` | a manual lap press |
| `Interval` | a guide step, with **`IntervalNotes`** carrying the step's own name and `IntervalType` its role (`Warmup`/`Interval`/`Cooldown`/`Finished`) |
| `Autolap` | the watch's automatic lap (check `Header.Settings.AutoLap`) |
| `Activity` / `Move` | whole-session rollups |

Each window also carries Duration, Distance, and Avg/Max/Min for HR, Speed, Cadence, Power,
Altitude and Temperature — so a rep's real duration and peak speed can be read straight off
instead of being reconstructed from a thresholded speed stream.

**The `Header` window is the richest single object in the file:** `EPOC`, `PeakTrainingEffect`,
`Feeling`, `MAXVO2`, `StepCount`, `PauseDuration`, per-zone durations for HR, speed, power **and
ZoneSense**, and `Settings.AutoLap` — which is how you tell a manual press from an automatic one.
It also names the **SuuntoPlus guide that actually ran**, under `Zapps` (`Id` and `ExternalId`).

### ⚠ This corrects a wrong conclusion recorded on 2026-09-17

That session's entry states the SML "carries no lap field" and that the athlete's presses "are not
recoverable." **Both are false.** The check behind them filtered the request by `streams`, and the
tool drops every sample that lacks the requested fields — so the lap windows were discarded by the
query itself before anything was inspected. The athlete: *"I am able to see the lap presses in the
suunto app."*

**A filtered `streams` request can never prove something is absent.** To ask whether a thing is in
the file, pull with `include_summary: true`, or with no `streams` filter at all.

## `DYNAMIC_DFA` in `tssList` is the receipt that ZoneSense ran

`workouts_list` returns a `tssList` with one entry per calculation method — `HR`, `PACE`, `POWER`,
`MET`, and sometimes **`DYNAMIC_DFA`**. That last one is computed from DFA a1, so **its presence
means ZoneSense was live for that session.** No extra call needed; it is in the listing already.

**Check it before asking the athlete whether ZoneSense worked.** On 2026-09-20 the brief asked him
to go verify ZoneSense on the Garmin strap, in the same turn as a pull whose payload carried
`{"trainingStressScore":63.24167,"calculationMethod":"DYNAMIC_DFA"}` for exactly that session. He
had already answered the question twice, and the data answered it a third time.

Absence is weaker evidence than presence — a short or fragmented session can lack it for reasons
that have nothing to do with the strap (2026-09-17's 5k has no `DYNAMIC_DFA`, and that run's
problem was the guide, not the sensor). **Read presence as proof, absence as a question.**

## A misbehaving chest strap wrecks ZoneSense far worse than it wrecks HR

**ZoneSense (DFA a1) is computed from beat-to-beat interval variability, not from heart rate.** A
few dropped or doubled beats barely move the average HR and completely destroy a1. So the
signature of a bad strap is **long stretches reading out of `ZS Z1` on a run that felt easy**,
with an HR trace that still looks broadly plausible.

`athlete/zones.yml` → `zonesense.chest_strap_required: true`, and it is the athlete's PRIMARY live
target. When he says the strap misbehaved, **discard the ZoneSense reading and the HR-derived
numbers together** — including `tss` where `calculationMethod` is `HR`, which runs high because
the artifact spikes look like work. Score the session off **pace and distance** instead, and
prefer the `PACE` or `DYNAMIC_DFA` entries in `tssList`.

**What the artifacts look like in the samples** (real, 2026-09-19, Polar strap):

| time | HR | |
|---|---|---|
| 19:57:54 | **67 bpm** | while running easy |
| 19:58:11 | **134 bpm** | +67 bpm in 17 seconds |
| 20:29:56 | **177 bpm** | at unchanged pace |
| 20:30:33 | **111 bpm** | -66 bpm in 24 seconds |
| 20:30 → 20:55 | **no samples** | a ~24 minute dropout mid-run |

Steps that size at steady easy pace are not physiology. **Look for them before reporting a max HR
as real** — the workout summary's `hrdata.max` happily reports the artifact.

## Never use the temperature field

**The sensor is inside the watch, against the wrist, so it largely reads body heat.** It is not an
ambient thermometer and no amount of conversion makes it one. Two real errors from one week: an
85°F outdoor run was recorded as ~72°F and written up as having "no heat confound", and a 72°F gym
was reported as 79°F. Wrong in both directions, so there isn't even a usable bias to correct for.

If temperature matters to the interpretation — and it often does, because ZoneSense self-corrects
for heat and a hot day genuinely lowers the aerobic threshold — **run
`scripts/heat_load.py --workout-json <the workout>`**. It decodes the workout's own GPS track and
pulls the real ambient temperature, humidity and solar radiation for that place and that hour,
plus the heat load in full sun and in full shade. Never infer temperature from the file, and no
longer ask the athlete for it — the one thing he still has to supply is `shade_pct`, how much of
the session was under canopy. See `rules/conditions.md`.

**`startPosition`, `stopPosition` and `centerPosition` are all `{0, 0}`** on every workout
checked — the position fields are not populated. The `polyline` field is the only real location
data in the payload; it is a standard Google-encoded polyline, and `heat_load.py` decodes it. A
workout with no polyline was indoors, which is also how the script decides whether outdoor
weather applies at all.

## Which route, which hill: check the track before asking him (2026-12-19)

**Those `{0, 0}` fields are what makes this look impossible, and they are the only thing that is
missing.** Location is in the payload, so **"was this the same hill as last time?" is a question
the data answers** — do not put it to the athlete first.

Athlete, 2026-12-19, after being asked which hill his strides were on: *"You should be able to see
my location for the strides, no?"* He could, the check took two calls, and it confirmed him to
within **3.3 metres**.

**Two sources, and you usually want both:**

| want | use |
|---|---|
| the whole route, to compare against another session | the `polyline` from `workouts_list` / `workouts_get` — Google-encoded, ~5 decimal degrees |
| where a specific rep happened | `workouts_sml` with `streams: ["Latitude","Longitude","UTC"]` |

**The SML fixes are in RADIANS.** `0.7483758` is `42.8787°` — multiply by `180/pi`. A value that
looks like 0.7 is not a truncated latitude.

**Match reps to fixes by time.** The `Interval` windows' `TimeISO8601` is the **END** of the
window, so a 20s rep spans `end - 20s` to `end`. **Watch `downsample`** — it is applied after the
stream filter, so a setting that leaves ~10s between samples will give a 20s rep two or three
fixes and some reps none at all. Missing fixes at that resolution are the downsample, **not** a GPS
dropout; do not report one as the other.

**Comparing two sessions:** decode both, then take the minimum distance from each of session A's
rep fixes to any point in session B's track. On 2026-12-19 vs 2026-09-15 that came out 0.0-3.3 m
across the whole rep stretch — **smaller than GPS noise, so the same road**. A real route change
shows up as tens or hundreds of metres; there is no ambiguous middle to agonise over.

**This is the third instance of one error.** Asking him to verify ZoneSense while holding a payload
with `DYNAMIC_DFA` in it (2026-09-20), claiming the SML has no lap field after a filtered query
(2026-09-17), and this. **Before asking him to confirm anything, check whether the pull already
says it.**

**One thing the GPS must NOT be used for: prescribing where he goes.** Same athlete, same evening,
five minutes later: *"Don't assume I'll always be on this hill. I'll probably pick it most of the
time but don't prescribe it."* **Two sessions on one hill is a preference, not a fixture.** Use the
track to identify what he did; keep the session's own wording (*"pick a hill you can run up hard for
20s"*) intact.

## Fragmentation

`wellness_sleep` returns **one item per sleep segment**, not per night. A fragmented night appears
as several items with the same-ish date and short durations — the night of 2026-08-01 came back as
five separate items totalling ~8h.

This matters because `rules/progression.md` scores fragmentation as its own signal and is explicit
that **3+ fragments is red regardless of total hours**. Summing durations and reporting "8h, green"
inverts the actual reading. Count the items before trusting the total.

### The segments arrive separately, and a lie-in delays them (2026-11-15)

**The watch uploads the night when the athlete gets up, not when he wakes.** So the segments of one
night can land minutes apart, and on a morning he sleeps in the early ones arrive alone.

2026-11-15, pulled twice 27 minutes apart:

| pulled | items for the night | total | HRV | resting HR | ladder |
|---|---|---|---|---|---|
| 08:32 | 23:20-03:34 only | 4h13 | 79 (48 samples) | 45 | **red** |
| 08:59 | + 03:48-08:09 | **8h34** | **86** (97 samples) | **40** | **green** |

**A 14-minute waking is enough to split a record in two.** Two segments is a bathroom trip, not
fragmentation — `rules/progression.md` sets the red line at 3+.

**How to spot a night that has not finished syncing**, before scoring it:

- one segment, timestamped before midnight, ending well before he got up;
- `avgHrvSampleCount` roughly half the usual (49 vs 80-100 here);
- **`wellness_recovery` balance disagrees.** Resources is sampled through the morning against the
  whole night, so 0.99 next to a "4-hour night" means the sleep data is incomplete, not that he is
  mysteriously recovered. It was right both times here.

**Re-pull rather than scoring it**, and see `SKILL.md` for the athlete's standing instruction to
offer the re-pull as a poll option.

## Treadmill distance is unreliable, and the laps stay raw after calibration

With no foot pod (`Settings.FootPodUsed: false`) the watch derives treadmill distance from wrist
motion, which over-reads — and **not by a constant factor**. On the 2026-08-05 run it over-read
~10% at 5.3mph but only ~2% at 6.3mph, because arm swing scales differently from speed.

If the athlete calibrates against the treadmill afterwards, the watch stores **both** figures and
they disagree:

| where | 2026-08-05 | which |
|---|---|---|
| `Header.Distance`, `totalDistance`, Move `Distance` | 9060m | calibrated |
| Move `DistanceMax`, Activity `Distance`, **sum of lap distances** | 9733m | raw |

So the summary is corrected but **the per-lap distances are not**, and any per-lap speed computed
from them is wrong. Derating laps by the summary ratio helps but can't fully fix it, since the
error isn't uniform.

**On a treadmill, the trustworthy per-block figure is the belt speed the athlete set × the lap
duration.** He sets speed precisely and the clock is exact, so that beats both stored distances.
Ask what speeds he ran rather than deriving them.

## Timestamps

Returned in local time with offset (`2026-08-05T01:04:55.520-04:00`). Unix-millisecond fields
(`startTime`, `stopTime`) need `/1000` and are best rendered in local time — the athlete runs
post-bedtime, so a UTC render silently shifts sessions to the wrong calendar day.

## Reading a workout against what was prescribed

`workouts_sml` with `streams` + `include_summary` returns per-lap windows. Useful fields per lap:
`Duration` (s), `Distance` (m), `Speed.Avg` (m/s → `1000/x` = sec/km), `HR.Avg` (Hz), `Ascent`,
`Descent`, and `IntervalNotes` — which carries the **step title from the pushed guide** (`EZ`,
`STRIDE`, `REC`, `FIND HILL`). That's how you match executed laps to prescribed steps.

`Header.ZoneSenseZones` gives `Zone1Duration` / `Zone2Duration` / `Zone3Duration` in seconds.
These sum to **less than** the activity duration — the difference is the ~10min ZoneSense cold
start, during which there is no reading at all. Report ZoneSense percentages as a share of
**tracked** time and say so, or the numbers won't reconcile.

## SML: use `Altitude` deltas for grade, never `VerticalSpeed` (found 2026-09-15)

**`VerticalSpeed` in the SML sample stream under-reports by roughly 4x** and will tell you a climb
is flat. On the 2026-09-15 hill strides it averaged +0.077 m/s over a rep that actually climbed
5.8 m in 19 s — a true mean of ~0.31 m/s. Reading it at face value produced a brief that told the
athlete his hill strides were "flat to slightly downhill" and built two further conclusions on top
of that. He corrected it: *"They were definitely on a hill, your data is wrong. That's a 12-15%
grade."*

**Do this instead.** Pull `Altitude` and `Distance` together and difference them across the window:

```python
climb = last["Altitude"] - first["Altitude"]
grade = 100 * climb / (last["Distance"] - first["Distance"])
```

`Altitude` is barometric, quantised to 0.2 m, and reliable for elevation *change* over tens of
metres. `GPSAltitude` arrives in separate samples and is noisier — prefer `Altitude`.

**Barometric altitude still smooths short features downward.** Averaged across a whole 20 s rep
the 09-15 strides read 7.1-9.7%; the athlete puts the pitch itself at 12-15%, and the 5-second
windows inside each rep run 8.6-11.4%. **A watch-averaged grade is a floor, not the grade of the
steep part** — say so rather than presenting it as the measurement.

## Repeat blocks: detect reps from the data, don't assume the prescribed window

Same session, same failure. Anchoring fixed 20 s windows on each rep (because the file said
`20s`) produced a clean monotonic pace ramp that **did not exist** — real rep durations were
17-23 s, and the apparent trend was an artefact of the windows.

**Find the reps by thresholding `Speed`** (e.g. contiguous runs above 2.5 m/s) and measure each
one over its own actual start and end. A `<name> Nx` header tells you how many to expect, which
is a check, not a window.

## The watch's VO2max estimate — where it actually lives

**As of 2026-11-14 this is the athlete's tracked goal metric** for the New Castle 10k block
(2027-04-25): *"My watch number as an estimate is what I'm going to aim to improve."* Lab testing
is ruled out.

**`workouts_extensions` returns a 500 for every key and every `types` combination tried** — the
`FitnessExtension` route does not work on this account. **Do not keep retrying it.**

**The number is in the SML header instead**, as `MAXVO2`, alongside `FitnessAge`,
`FitnessAgeClassification`, `EPOC` and `PeakTrainingEffect`. Retrieve it without pulling the whole
blob by filtering the samples away and keeping only the summary:

```
mcp__suuntool__workouts_sml(key=<key>, streams=["Nonexistent"],
                            downsample=100000, include_summary=true)
```

`streams` matching no field drops every sample, so even a 19-hour race comes back well under the
1 MB cap. The header is the last entry in `summary.Samples`.

### Readings so far

| date | workout | `MAXVO2` | `FitnessAge` | `EPOC` | `PeakTrainingEffect` |
|---|---|---|---|---|---|
| 2026-08-23 | 5k PR time trial, 25:44 | **48.6** | 33 | 199.2 | 5.0 |
| 2026-10-17 | Ghost Train, 100.1km in 19h27 | **48.0** | 34 | 46.5 | 2.8 |
| 2026-12-19 | Hill strides, 6x20s, 60min mostly easy | **47.2** | 35 | 58.5 | 3.1 |
| 2026-12-20 | Threshold, 15min at ~5:08/km | **48.2** | 33 | 110.1 | 3.9 |

**Trust the 5k reading and discount the race one.** The estimate is modelled from the HR/pace
relationship during running, so it needs sustained running at a decent intensity to be meaningful.
The race was 19h27 at 62% of max HR with 67,574s of its 70,035s in ZS Z1 — that is close to the
worst possible input for it, and the lower `PeakTrainingEffect` (2.8 vs 5.0) says the watch agrees.

**So the baseline to beat is 48.6, from 2026-08-23.**

### Two things to say when reporting it

- **It barely moved across the entire Ghost Train block** — 48.6 to 48.0 in eight weeks of ultra
  training. Flat is the honest reading, and it is the strongest available argument for making this
  the next block's target.
- **Expect it to DROP first.** After 30 days with no running, the early restart runs are slow and
  deconditioned, which is exactly what the estimator reads as a lower number. A dip in
  November/December is the expected shape, not a failure, and the athlete should be told that
  before he sees it.
- **A 1-2 point move is noise.** Two readings eight weeks apart differed by 0.6 through a whole
  training block. Look for a trend across several good-quality readings, not a single number.

### A reading off a mostly-aerobic session is an ARTIFACT, and the correction is not a fitness gain

**Athlete, 2026-12-20:** *"VO2 estimate errors are typical when the workout is mostly aerobic. I'm
not surprised by that jump."*

**47.2 on 12-19 and 48.2 on 12-20 are one day apart.** Nobody gains a point of VO2max overnight, so
**the move is the estimator finding its footing, not him changing.** 12-19 was 60min that was
mostly easy running with six 20s reps in it; 12-20 was 15min at ~5:08/km, which is the kind of
sustained HR/pace relationship the model is built on. **The low reading was the error and the high
one is the correction** — not the other way round.

**This is the same mechanism as the Ghost Train 48.0 two entries up, and it generalises:** the
estimate degrades in proportion to how little hard running it has seen. Four months of easy running
and a 30-day layoff is a long time with no usable input.

**What this corrects:** `log/2026-12-19.md` read 47.2 as deconditioning showing up in the number,
citing the "expect it to DROP first" bullet above. **The deconditioning is real; the 1.4-point size
of the drop was mostly the estimator.** Both bullets stay true — just don't attribute a move to
fitness when the input quality changed underneath it.

**How to report a reading, in one line:** say what session produced it. *"48.2 off a threshold
block"* and *"47.2 off an easy hour"* are not comparable numbers, and a table of bare values
invites exactly that comparison. **Prefer readings from sustained hard running**; the 01-02 5k is
the next good one.
