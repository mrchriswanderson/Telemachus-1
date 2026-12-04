---
name: cs03-partless-power-check
description: Change set cs03 -- partless mode's power check -- in partless mode partPaused asked for an antenna's power, switch and part that partless mode does not have, so every gated value (the flight group's among them) answered the status code 2; now partless mode passes those checks
metadata:
  status: current
  owner: Chris
  written: 2026-12-03
---

# cs03 -- Partless mode's power check

| | |
| --- | --- |
| **Change set** | `cs03` |
| **Status** | `AWAITING REVIEW` (2026-12-03): coded, compiled; uncommitted; not yet in the game |
| **Touches** | `Telemachus/src/SystemHandlers.cs` (1 marker: `partPaused`); `Telemachus/src/TelemachusBehaviour.cs` (1: `IsPartless`, the read-only view of the existing `isPartless`) |
| **Upstream** | F01 in [`upstream-tracking.md`](../upstream-tracking.md): to offer |
| **Order** | **Never before [cs02](cs02-read-only.md)** (sec. 3) |

## 1. What was seen (2026-12-03)

The first flight watched with Telemachus (partless, KSP AI Bridge's game): Houston showed the throttle as 1 or 2
while the craft's throttle was something else. The values were not values: they were `partPaused()`'s status codes.

`DataLinkHandlerBase.process` hands back a placeholder entry, whose value is `partPaused()`'s code, whenever that code
is not 0. `partPaused()` (`SystemHandlers.cs`) gives:

| Code | When |
| --- | --- |
| 5 | Not in flight |
| 1 | The game is paused (`FlightDriver.Pause`) |
| 2 | No Telemachus antenna has power (`!TelemachusPowerDrain.IsAnyActive`) |
| 3 | No antenna is switched on (`!IsAnyToggled`) |
| 4 | The craft has no Telemachus part (`!VesselChangeDetector.hasTelemachusPart`) |
| 0 | Otherwise: the value is read |

Partless mode (`PARTLESS` 1 in `config.xml`) only makes `hasTelemachusPart` true. With no antenna there is nothing
to have power or be switched on, so the code is always 2 in flight: every value behind the check (the flight group,
`FlightDataLinkHandler`, among them) reads as 2, and 1 while the game is paused.

Since upstream's commit `96a4912` (2026-03-08, "fix: per-instance antenna state and sensor cache casing (#9, #48)"),
which made the antenna's state per part; in the 1.12.0 release.

## 2. The change

In `partPaused()`, after the pause check: `if (TelemachusBehaviour.IsPartless) return 0;`. Partless mode then reads
every value in flight, and still gives 1 while the game is paused, as upstream does. `IsPartless` is a public,
read-only view of `TelemachusBehaviour`'s private `isPartless`, which is set from `PARTLESS` when the config is read.

## 3. Why it waits for cs02

The same check guards the flight group's **commands** (staging, abort, the throttle, SAS, the action groups), and
those of the fly-by-wire, MechJeb, FAR, Kerbalism, Astrogator and landing handlers: in partless mode they have done
nothing since `96a4912`. This change brings them back. Only [cs02](cs02-read-only.md)
keeps them refused, so this change goes in with it or after it, never alone. (The time group's commands, pause, warp,
quicksave, quickload and revert, have no such check and run in upstream's partless mode today; cs02 refuses them
too.)

## 4. How it was tried

- 2026-12-03: compiled with cs01, cs02 and cs04 (0 errors, upstream's 4 warnings).
- **Not tried in the game yet.** To try it, at the next game restart with this build, in flight with partless mode:
  `f.throttle` reads the craft's throttle (not 2); `p.paused` reads 0, and 1 while paused; `/api/f.stage` is still
  refused (cs02).

## 5. What retires it

Upstream fixing F01 in a release we merge.

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | Written and coded (KSP AI Bridge's `cs26` item j; the order with cs02 from the playing session, confirmed on form `Mac-1203-9fa5`). |
