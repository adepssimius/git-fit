---
date: 2026-12-22
sport: Run
name: Threshold — 2x10min
type: tempo
block_week: 29
distance_km: 7.4
duration_s: 2880
target_mode: pace
brief: >
  2x10min threshold, 3min jog between.
follow: >
  Pace, not ZoneSense: 5:25-5:35/km for each 10min block, on flat ground. ZoneSense lags ~2min behind a pace change, so glance at it between reps only. Hold block 2 at the same pace as block 1.
intent: >
  The first genuine workout of the restarted cycle, and the first of two threshold sessions that
  make the 01-02 time trial worth running. The original version of this session (12-01) was never
  run — a 4.4km jog at 8:25/km happened instead — so the TT still has nothing sustained behind it.

  **FLIPPED TO PACE 2026-12-20, from the athlete's report on the 12-20 continuous block.** He asked
  *"maybe a pace target is more appropriate? I'm generally going to find flat ground for threshold
  efforts"* — and he is right, with the data behind him. On 12-20 ZoneSense spent roughly two-thirds
  of a 15min block reading `ZS Z1` while HR sat 13:40 in Friel Z4/Z5; chasing the top of `ZS Z2` on
  a lagging screen put him at 4:42/km inside the first 90 seconds, which is faster than his 5k PR
  pace. Full numbers in [log/2026-12-20.md](../log/2026-12-20.md).

  **The old reasoning, now superseded:** a 10min rep is well inside ZoneSense's ~2min window so it
  tracks properly. **True about the steady state, wrong about the transition** — a1 is computed over
  a rolling ~2min window, so the first ~2min of every rep reads the intensity he has just left, and
  that is exactly where the pacing error gets made. **`AGENTS.md` invariant 4 already said pace
  first for reps >=9min**; the 12-13 version inverted it.

  **BAND SET BY THE ATHLETE, 2026-12-20 21:04.** The first version of this edit put it at 5:35-5:45
  on the reasoning that `zones.yml`'s `threshold: 5:25` is optimistic five runs into a restart.
  **His answer: *"The optimistic pacing won't be a problem. I'm going to hit it or die trying. I'm
  stubborn like that."*** So the band is **5:25-5:35 — `zones.yml`'s own threshold at the fast
  end**, not a number invented downward on his behalf. He does not want the plan hedged for him,
  and he is the only source on what he can hold.

  **The one thing that costs him, said once and not repeated:** "hit it or die trying" is a race
  tactic, and this session is two blocks. **Block 1 at 5:15 and block 2 at 6:10 is less threshold
  work than two blocks at 5:30** — which is why `follow:` now says hold block 2 at block 1's pace
  rather than the old "block 2 slower is information." **Even pacing is the whole skill here**, and
  12-20 showed what happens without it: 4:42/km in the first 90 seconds.

  **Threshold rather than intervals, deliberately.** It is continuous rather than repeated and the
  force per stride is far below VO2max work, so it is the right first hard session off a layoff —
  and it is the specific preparation a 5k needs, since a ~26min 5k is run near threshold rather than
  near VO2max.

  **Two of these before the test rather than one** (the second is 12-29). A single threshold session
  was enough when the ramp-in sat three weeks off a layoff. **The ramp-in is three weeks now because
  the TT had to move clear of Christmas** (w29.md), and a second threshold session is the best use of
  the extra week — the TT's number sets the interval paces for the rest of the cycle, and nothing
  sustained has been run since August.
origin: authored
published:
  suunto: 2026-12-20T21:06:00-05:00  # guide 1ddwl2nx, RE-PUSHED with the pace targets at his
                                     # request. guides_update in place — the file stem is
                                     # unchanged, so a fresh upload would collide on externalId
                                     # git-fit-2026-12-22-threshold. Server echoed the full
                                     # description back: brief+follow is 228 chars, inside the
                                     # 256 cap, so nothing was truncated this time.
                                     # Pushed ~36h before the session, not 19min like 12-19.
---

Warmup — easy
- 15m ZoneSense Z1

Threshold 2x
- 10m 5:25-5:35/km Pace
- 3m 7:10-7:40/km Pace

Cooldown
- 10m ZoneSense Z1
