# Publishing — MCP push procedure and idempotency

No CI in this phase. Publishing is an LLM session, using the Suunto MCP tool and the Liftosaur MCP
tool directly, following this procedure.

**Liftosaur MCP status: connected and in use** (`.mcp.json`, project-scoped, `https://www.liftosaur.com/mcp`).
`strength/program.liftoscript` is live in the account as **"Ghost Train Block"** (program id
`haqytaxt`), pushed via `mcp__liftosaur__update_program`. Before writing or editing that file,
call `mcp__liftosaur__get_liftoscript_reference` — Liftoscript has sharp edges that don't match
intuition from other DSLs (see `strength/notes.md` for the specific ones that bit us: a timed hold
needs an explicit rep count before the duration — `3x1 30s|30s`, not `3x30s|30s` — and cross-week
carry-forward could not be made to work reliably, so every week is written out in full).

## Endurance sessions → suuntool MCP

**The body is not what gets pushed.** An earlier version of this file said to "push the body (the
intervals.icu-syntax text)" directly. That was never true: `suuntool` is byte-transparent —
`guides_upload` sends whatever zip bytes it is handed and never opens or validates the archive.
The watch wants a `guide.json` step tree in absolute wire units, so the markdown has to be compiled
and packed first, by scripts in this repo:

```bash
python3 scripts/compile_guide.py endurance/2026-08-04-easy-strides.md   # -> guide.json
python3 scripts/pack_guide.py    endurance/2026-08-04-easy-strides.md --base64
```

Then pass that base64 to `mcp__suuntool__guides_upload`. `suuntool` needs `--allow-write`.

### ⚠ ~~A guide cannot be uploaded for today or the past~~ — DISPROVEN 2026-10-02

**A guide WAS uploaded with `localDate` equal to the server's current UTC date.** Athlete, after
being told it would fail: *"Try it anyway."* It worked.

| | |
|---|---|
| server clock at the attempt | **2026-10-02 14:18 UTC** |
| guide `localDate` | **2026-10-02** — the server's own today |
| result | **accepted**, guide `yvzoeklw`, no error |

**So the rule as written was false**, and the pinning workaround it motivated was never needed for
same-day guides.

#### What actually failed on 2026-09-24, most likely: an externalId collision

**`guides_upload`'s own tool description says so:** *"A guide.json externalId that collides with an
existing guide returns a server error (exit 5) with the server's own 'Conflict' description — there
is no dedicated conflict code."* **A bare 500 is exactly what an undifferentiated conflict looks
like.**

**And 09-24 was a RE-PUSH**, which is the collision case: the night-run guide `j7iuqrlx` already
existed. Today's upload carried a brand-new externalId (`git-fit-2026-10-02-lap-simulation-2`) and
sailed through on the server's today.

**The 09-24 evidence fit the date theory only by coincidence** — "today failed, +2 days worked" is
equally consistent with "the re-push collided, the new file did not."

#### It should never have survived this long, and the reason is a reusable one

**Athlete, 2026-10-02:** *"Runna can push a same day session, you should be able to as well."*

**That argument was available from the day the rule was written, and it is stronger than the test
that eventually disproved it.** Runna pushes same-day workouts to the same watches through the same
Suunto API. **A shipping product visibly doing X is strong evidence the platform permits X** — far
stronger than one 500 from one re-push.

**The general rule, which applies well beyond guides:** when a note in this repo claims the platform
*cannot* do something, and a product in the athlete's own hands demonstrably does it, **the note is
wrong until proven otherwise.** A single failed call is evidence about that call, not about the API's
capabilities. **Write "this failed for me and I do not know why" rather than inventing the
constraint that would explain it** — the invented constraint then gets obeyed by every later session
and the workaround calcifies. That is exactly what happened here: one 500 became a rule, the rule
became a pinning workaround, and the workaround ran for eight days.

#### What to actually believe

- **Uploading for the server's current UTC date works.** Demonstrated.
- **A strictly PAST `localDate` is still untested.** Do not assume either way.
- **On any 500, check for an externalId collision FIRST** — a guide already exists for that
  date-derived id. `guides_list` shows them. Changing the content of an existing guide needs
  `guides_update` or a delete-then-upload, not a fresh upload.
- **Publishing a day or more ahead is still good practice**, just not a server requirement.
- `mcp__suuntool__doctor` gives `servertime` and is still worth checking; it just is not usually the
  answer.

**The error says nothing useful.** If an upload 500s, **check `guides_list` for an existing guide
with the same date-derived externalId first** — that is the documented conflict case and the likeliest
cause. Then compare `localDate` against the server clock. Do not touch the step tree until both are
ruled out.

### ⚠ AN UNPIN DOES NOT RELIABLY STICK — pin the RIGHT guide instead (2026-10-02)

**`t3gb6ydg`, the 08-23 5k TT, has now been found pinned twice after being unpinned.** It was
unpinned on 2026-09-24, found pinned again and unpinned on 2026-10-01 (the call returned
`pinned: false`), and was **pinned again by 2026-10-02**. Cause unknown — the app or the watch may
re-pin on sync, or the unpin may not persist server-side.

**So unpinning a stale guide is not a reliable way to get the right guide to the top.** Do not treat
a successful unpin response as the end of it.

**The robust move is to PIN THE SESSION HE IS ABOUT TO RUN.** A deliberate pin puts the right guide
first regardless of what else drifts back. Unpin the stale one as well if you like — just do not rely
on it.

**And verify with `guides_list` afterwards rather than trusting the pin/unpin response**, which
reports the call's immediate result and evidently not the durable state.

**AMENDED 2026-12-27: `guides_list`'s own `pinned` field was stale too. Use `guides_priority`.**
After pinning `f7jtp9ip` (Tue 12-29) the pin call returned `pinned: true`, and the very next
`guides_list` reported **`pinned: false`** for it — while still showing `lw2zdxso` and `t3gb6ydg`
as `pinned: true` after both had just been unpinned. **So neither the call response nor
`guides_list` could be trusted on the same request.** A second pin, then
**`guides_priority`, settled it: `f7jtp9ip` is first in the order.**

**`guides_priority` returns the account's guides in priority order, most recently pinned first.**
That ordering is the thing the watch actually uses, so it is the honest check — and unlike the
`pinned` booleans it answered correctly on the first read. **Verify a pin there, and if it is not
first, pin again and re-check rather than assuming the response.**

**The unpins still did not stick** — `t3gb6ydg` (the August TT, now unpinned four separate times)
and `lw2zdxso` both remain pinned, sitting 2nd and 3rd behind the deliberate pin. **That is
survivable precisely because the pin worked:** stale guides behind the right one are clutter, not a
wrong session on the watch face. It is the fourth confirmation that unpinning is not a tool to rely
on.

**When the date genuinely cannot be fixed, PIN the guide instead.** `guides_pin` is independent of
`localDate`, so a guide filed under the wrong day still comes up first on the watch. **This is now a
fallback rather than the standard move** — since a same-day upload works, prefer uploading a
correctly-dated guide and deleting the stale one. Unpin whatever was pinned before, or he gets two
candidates.

1. **Push a rolling ~2-week window**, not the whole plan at once. The plan is meant to adapt to how
   training actually goes (see `rules/progression.md`), and pushing far-future sessions that will
   likely be revised is wasted work and watch clutter.
2. For each `endurance/*.md` file in the window:
   - Skip if `publish:` is false in frontmatter (meeting-time walks tracked in-repo only, and the
     race file). **Compare case-insensitively** — the repo contains both `false` and `False`, and a
     case-sensitive check silently publishes ten sessions that opted out. `compile_guide.py`
     already refuses these; don't reintroduce the check by hand.
   - Skip if `published.suunto` is already set **and** the file hasn't changed since — this is the
     idempotency check. There is no separate ledger; the frontmatter field is the source of truth.
     The packer is deterministic (fixed mtime, stable JSON serialisation), so "has this changed" is
     a plain `sha256` comparison of the archive, not a judgment call.
   - Otherwise compile, pack, and upload.
   - On success, write the current timestamp into `published.suunto` in that file.
3. If compilation errors, check `rules/endurance-authoring.md` first — most failures are a syntax
   gotcha (bare `m` for meters, a rest step with no target), not a tooling problem.
4. **`owner` is deliberately not set** in either `manifest.json` or `guide.json`. The server echoes
   back `"Suunto"` regardless of what is uploaded, so any value is fiction. If a future server build
   requires the key to be present, set `OWNER` in `scripts/compile_guide.py` — it must then match in
   both files or the archive is rejected before upload.

### The reference implementation — match it, don't invent

**2026-08-06.** After a guide rendered as a blank screen on the watch, the athlete rebuilt the same
two workouts in **Suunto's own Workout Planner** and they were downloaded with `guides_download`
for comparison. Those archives are the ground truth for this format. What the comparison showed:

**There is no `manifest.json`.** Suunto ships `guide.json` + `icon.png`, nothing else. This file
previously claimed a manifest was required and that its `owner` had to match guide.json's or the
upload would 400. All of that was invented and is now removed from `pack_guide.py`.

**The hand-rolled step shape was missing most of what the watch renders.** Every one of these came
from the reference and is now emitted:

| | |
|---|---|
| `lap: {type:"manual", hidden:true}` | replaces an invented `createManualLap: true` |
| `phase` | `warmUp` / `interval` / `rest` / `coolDown` / `finished`, at step level AND in `extensions` |
| `alerts` | `condition` + `countdown: {type:"standard"}` — this drives the on-screen prompt |
| `"title": "target"` | on target fields |
| `notification` steps | a preview screen before each PHASE CHANGE, not before each step |
| `notification: {type:"default"}` | on interval and rest steps |
| `options: {repeatNumberPreferred: true}` | on the WORK step inside a repeat only — this is what makes the watch count reps |
| trailing `finished` step | triggerless, closes the guide |
| `extensions["com.suunto"]` | phase, isCustomNameSet, uuid |

A 5-block workout therefore compiles to **8 steps**, not 5. If a future change makes that number
match the block count again, notifications have been dropped and the guide will render poorly.

**UUIDs are deterministic here** (`uuid5` over a fixed namespace + session stem + index) even
though Suunto emits random v4s. The idempotency check in this file is a sha256 of the archive, and
random uuids would make every session look changed on every compile.

**Honest caveat:** matching the reference did not *prove* which missing field caused the blank
screen — the 2026-08-04 guide displayed correctly while missing all of them. Matching a known-good
implementation is the fix regardless, but if a blank screen recurs after this, the cause is
environmental and this section is a red herring.

### 500 "General error" on upload — bisect before blaming the archive (2026-08-24)

A structurally valid archive can still draw `{"code":"500","description":"General error"}` from
the upload endpoint, and the error carries zero information. It happened to the 5k TT guide, and
the bisection that found it is worth keeping because every intuitive suspect was innocent:

1. **Prove the POST path first.** Re-upload an archive the server already holds — a healthy path
   answers **409 Conflict** (a real error code, from the externalId collision) and creates
   nothing. If the known-good archive also 500s, the server is down; stop debugging the archive.
2. **Bisect with scratch stems, then delete.** Variants uploaded under throwaway stems get
   distinct externalIds, so successes don't squat the real one. Delete them with `guides_delete`
   when done. The 5k TT bisection cleared, in order: the full step body (repeat-free km splits,
   20s strides), a digit-leading `name:`, the description's apostrophes and truncated
   shortDescription.
3. **What was actually poisoned: the externalId/uuid family derived from the file stem.** The
   byte-identical session under stem `2026-08-24-5k-tt` uploaded first try; under
   `2026-08-24-5k-time-trial` it 500'd every time, including the very first attempt on a fresh
   externalId — so this is not a tombstone from a failed create, and the true mechanism is
   unknown. The fix is prosaic: **rename the file stem and re-pack** (externalId and the
   deterministic uuids both reseed), and leave a note in the session's `intent:` so nobody
   renames it back.

### RESOLVED 2026-08-05: the trainer rides publish fine

This section used to say the nine `sport: Ride` sessions could not be published, because they
targeted `%FTP` and `bike.ftp_w` is null. That was fixed when the ride files were rewritten to
HR bands (`- 70m Z2 HR 85-95rpm`, `- 10m 65-72% HR 85rpm`), which the compiler resolves from the
LTHR-based zone table. All nine compile and the 08-06 ride is live (guide `vnsbcek5`).

**Give every block a section header.** The ride bodies originally had *no* headers at all — just
bare `- ` steps — so every step compiled to the fallback title and the watch showed three steps
all called `Step 1`. Headers added 2026-08-05 (`Warmup` / `Z2 base` / `Cooldown`, with `Z2 base`
added to `TITLE_RULES` as `Z2 BASE`). A missing header is not a compile error, so nothing catches
this but reading the compiled output before pushing — do that.

## Strength program → Liftosaur MCP

`strength/program.liftoscript` is pushed as a whole program (`mcp__liftosaur__update_program`,
`id: "haqytaxt"`), not per-session. Push it whenever it changes materially (a new week appended, an
exercise substitution, a real-weight correction from `athlete/maxes.yml`).

Before pushing:
1. `mcp__liftosaur__get_liftoscript_reference` if it's been a while — the syntax has non-obvious
   traps (see `strength/notes.md`).
2. `mcp__liftosaur__list_custom_exercises` if the edit introduces a new exercise name not in
   `mcp__liftosaur__list_exercises`'s built-in list — reuse an existing custom by exact name rather
   than creating a duplicate, or workout history linkage breaks.
3. Validate with `mcp__liftosaur__get_program_stats` (structural — catches parse errors, gives a
   volume/muscle-group sanity check) and spot-check at least one new/changed week with
   `mcp__liftosaur__run_playground` using real `complete_set(...)` commands, not just a bare
   request — a syntactically valid week can still resolve the wrong weight at runtime.
4. Push with `update_program`, then re-read with `mcp__liftosaur__get_program({id: "current"})` or
   `list_programs` to confirm the live version matches what was intended.
5. Keep the local `strength/program.liftoscript` byte-for-byte in sync with what's live — write the
   tool's returned `text` back to the file rather than assuming the push matched what was sent.

## Idempotency — why frontmatter, not a separate ledger

`published.suunto: <ISO timestamp> | null` on every endurance file is the entire idempotency
mechanism. This deliberately avoids a separate "already pushed" list, which would drift from the
files it's tracking the moment someone edits a file without updating the ledger. If a file's body
changes after it was published, clear or update `published.suunto` as part of that edit so the next
publish pass knows to re-push it.

## What a future CI pipeline would need (out of scope now, but the layout anticipates it)

- A cron or webhook trigger on merge to run the same rolling-window push described above.
- The same frontmatter fields (`published.suunto`, `publish: false`) work unchanged as the
  idempotency and skip mechanism — no schema change needed to automate this later.
