---
name: cs04-feed-real-time
description: Change set cs04 -- the live feed on real time -- the WebSocket's update rate was timed by Unity's game clock (Time.time), which stops while the game is paused and runs fast under physics warp; now by Time.unscaledTime, so the feed keeps its rate
metadata:
  status: current
  owner: Chris
  written: 2026-12-03
---

# cs04 -- The live feed on real time

| | |
| --- | --- |
| **Change set** | `cs04` |
| **Status** | `AWAITING REVIEW` (2026-12-03): coded, compiled; uncommitted; not yet in the game |
| **Touches** | `Telemachus/src/TelemachusBehaviour.cs` (1 marker: `Update`, the time passed to `UpdateRequired`); `Telemachus/src/KSPWebSocketService.cs` (1: `SendDataUpdate`, `lastUpdate`) |
| **Upstream** | F02 in [`upstream-tracking.md`](../upstream-tracking.md): to offer |

## 1. What was seen (2026-12-03)

KSP AI Bridge's AI Freeze holds the game with its own pause while the AI thinks. Watching with Houston, the live
values stopped for as long as the game was held, and came back when it ran again.

Each WebSocket client is sent an update when `UpdateRequired(time)` finds that its rate (`rate`, in milliseconds,
500 by default) has passed since `lastUpdate`. Both sides used `Time.time`, Unity's game clock, which stops while `Time.timeScale` is 0
(the game paused) and runs faster under physics warp. So a paused game sent nothing at all, and physics warp sent more
often than asked.

## 2. The change

`Time.unscaledTime` (real time since the game started) at both places: the time passed to `UpdateRequired` in
`TelemachusBehaviour.Update`, and `lastUpdate` in `KSPWebSocketService.SendDataUpdate`. `Update` runs every frame
whether the game is paused or not, so the feed keeps its rate. A paused game's values do not change, but the client
sees that the link is alive, and `p.paused` reads 1.

Values behind the antenna check (`partPaused`, [cs03](cs03-partless-power-check.md)) still read as the status code 1
while the game is paused, as upstream has it; F03 asks upstream about that.

## 3. How it was tried

- 2026-12-03: compiled with cs01 to cs03 (0 errors, upstream's 4 warnings).
- **Not tried in the game yet.** To try it, at the next game restart with this build: Houston (or a WebSocket client
  at `rate` 500) keeps receiving while the game is paused, about two a second; under 4x physics warp, still about two a
  second.

## 4. What retires it

Upstream taking F02 in a release we merge.

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | Written and coded (KSP AI Bridge's `cs26` item k; Chris, form `Mac-1203-9fa5`, answer 1 "Yes"). |
