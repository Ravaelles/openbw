# Research: why a "PASS" can be a draw, and why a run takes 30 s

No code changed. Findings only.

---

## 1. "PASS: KILLED:0 LOST:0 TIMES_HIT:14" - not a counting bug

The verdict rule in `scripts/build-openbw.sh` is:

```
FAIL  if the run timed out (exit 124)
FAIL  if frames <= 100
PASS  otherwise        <- combat is NOT required
```

`KILLED/LOST/TIMES_HIT` are printed for the reader, but **only frames decide**
pass/fail. Earlier versions treated "no combat" as failure; the current rule
accepts any completed match, so 14 hits with 0 kills is a legitimate PASS.

### Was that run a real fight?

```
frames=486, units 30/137/171/19..., HIT rows = 14, KILLED = 0
```

14 `HIT` rows means damage was dealt 14 times. Zero kills means nobody's pool
ran out within 486 frames - a Dragoon firing ~30-frame cooldowns at 20 damage
cannot kill a 100 hp target 14 times over. So the run is **a real exchange that
did not resolve**, not an empty game.

### The gap worth knowing

"PASS" currently answers *"did the engine host and simulate a match?"*, not
*"did anything meaningful happen?"*. For regression purposes those are different
questions and only one is being asked. If a "real fight" check is wanted, the
materials are already parsed: `KILLED`, `LOST`, `TIMES_HIT` and `frames`.

---

## 2. Why 30 s for a 486-frame game

Timeline measured from `run-openbw-ums.sh`:

| stage | what happens | time |
|---|---|---|
| bot rebuild check | jar freshness (skipped when current) | 0-2 s |
| host start + publish wait | launcher boots, socket, game published | 1-3 s |
| bot run | `wait "$BOT_PID"` | **until the bot exits** |
| kill budget | `timeout -k 5 $HOST_KILL_SECONDS` (30 s) is the ceiling, not the wait | - |

The bot process is what dominates. Three reasons it does not exit early:

1. **The bot decides when to exit.** Atlantis exits when *its* match ends, and it
   keeps running while the server keeps feeding frames. 486 frames at the
   server's real-time pace is ~20 s of wall clock.
2. **The host is capped, not paced.** `FORCE_END_GAME_AFTER_REAL_SECONDS=30`
   tells the server to end the game after 30 wall-clock seconds. It is a kill
   switch, not a fast-forward.
3. **`gameOver()` cannot fire for an AI module.** In `BWData.cpp:1528` it reads
   `sync_st.local_client->player_slot`; a filesystem AI module has no client, so
   the slot is `-1` and `done()` is always false. A module-only game therefore
   never reports "over" - only the launcher's own loop or the timeout ends it.

---

## 3. What actually controls speed

### a) The server runs in real time

`BWAPILauncher` does `while (!gameOver()) { update(); nextFrame(); }` with no
throttle, but **`nextFrame()` is gated on `hasSynced()`**: the game advances one
frame per accepted client sync. So the pace is set by the slowest participant
(the bot). OpenBW can simulate much faster; the *protocol* makes it wait.

Evidence: the bot log shows `Total time: 486` frames for a ~20 s wall-clock run -
about 24 frames per second, i.e. exactly real-time.

### b) Frame-based end conditions are the lever

The server already supports ending on its own terms
(`FORCE_END_GAME_AFTER_REAL_SECONDS`). If a run should end at "N frames" or "the
game is decided", the condition must be expressed in a place the server checks,
not in the shell around it.

### c) The shell waits for the bot, not the game

`wait "$BOT_PID"` is the only blocking call. Nothing polls the game state from
the shell, so even when the game is finished the script waits for the JVM.

---

## 4. Options, cheapest first (not implemented)

| option | effect | cost |
|---|---|---|
| add `--frames N` / poll `run.txt` for an end marker | script exits when the game ends, not when the bot does | small, script only |
| read the bot log for `Defeat`/`Total time` and stop the host then | removes the remaining wait | small, script only |
| set `FORCE_END_GAME_AFTER_REAL_SECONDS` lower for short matches | shorter fixed cap | trivial, but still wall-clock |
| add a frame budget the server honours (`FORCE_END_AFTER_FRAMES`) | true fast-forward for regression runs | engine change, one comparison |
| decouple simulation speed from sync (`hasSynced` bypass for module-only games) | real speed-up, but changes the protocol contract | engine change, risky |

The honest ranking: **the first two are free and recover most of the wasted
time**; the last two are what "OpenBW is fast" actually needs, and they collide
with the sync design that every client depends on.

---

## 5. Recommendation

1. Fix the *reporting* wording first: a run with 0 kills is not a "draw" - it is
   a completed match; say so, and optionally add a separate "combat happened"
   check using the values already parsed.
2. Fix the *waiting* second: stop the host as soon as the bot log reports the
   match ended, instead of always burning the 30 s budget.
3. Only then consider frame-budget fast-forward, which is an engine change and
   should be judged against the sync contract described in section 3.
