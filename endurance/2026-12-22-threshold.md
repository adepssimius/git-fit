---
date: 2026-12-22
sport: Run
name: Threshold — 2x10min
type: tempo
block_week: 29
distance_km: 7.4
duration_s: 2880
target_mode: effort
brief: >
  2x10min threshold, 3min jog between.
follow: >
  ZoneSense is the instrument — hold the UPPER part of Zone 2 for each 10min block. If pace and ZoneSense disagree, ZoneSense wins. Do not race it: block 2 slower than block 1 is information, not failure.
intent: >
  The first genuine workout of the restarted cycle, and the first of two threshold sessions that
  make the 01-02 time trial worth running. The original version of this session (12-01) was never
  run — a 4.4km jog at 8:25/km happened instead — so the TT still has nothing sustained behind it.

  **Why ZoneSense and not pace, trimmed out of `follow:` on 2026-12-13** when brief+follow came to
  526 chars against the watch's 256 cap: a 10min rep is well inside ZoneSense's ~2min window so it
  tracks properly, while `zones.yml`'s `threshold: 5:25` dates from August and is stale in a known
  direction. The watch gets the instruction; the reasoning lives here.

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
  suunto: 2026-12-13T19:07:00-05:00  # guide 1ddwl2nx
---

Warmup — easy
- 15m ZoneSense Z1

Threshold 2x
- 10m ZoneSense Z2
- 3m 7:10-7:40/km Pace

Cooldown
- 10m ZoneSense Z1
