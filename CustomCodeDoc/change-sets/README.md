---
name: change-sets
description: The register of every change our fork makes to upstream's files (TeaGuild/Telemachus-1), by number -- what each one is, its status, its document and where an upstream merge could collide with it. Check every upstream merge against it.
metadata:
  status: current -- four change sets, cs01 to cs04
  owner: Chris
  written: 2026-12-03
---

# Change set register

**What this is.** Every change our fork makes to a file that belongs to upstream, by number. Upstream does not know
about any of them, so an upstream release can undo one silently. **Check every upstream merge against this list.**

**What this is not.** Files of our own (`CustomCodeDoc/`, `CustomCodeBuildScripts/`) are not change sets: upstream
never touches them. Offers to upstream are in [`upstream-tracking.md`](../upstream-tracking.md).

> **Prefer no change set.** Offer the change upstream, or put it in a file of our own, first
> ([style-guide](../style-guide.md) sec. 2). A change set is what is left when neither will do.

## 1. The register

| # | Change set | Status | Document | Collision files | Upstream |
| --- | --- | --- | --- | --- | --- |
| `cs04` | The live feed on real time: the WebSocket's rate timed by `Time.unscaledTime`, so the feed goes on while the game is paused (KSP AI Bridge's AI Freeze holds the game with its pause) and is not sped up by warp | `AWAITING REVIEW` (compiled; not yet in the game) | [cs04](cs04-feed-real-time.md) | `Telemachus/src/TelemachusBehaviour.cs` (1 marker), `Telemachus/src/KSPWebSocketService.cs` (1) | F02, to offer |
| `cs03` | Partless mode's power check: in partless mode `partPaused` no longer asks for an antenna's power, switch or part, so the flight values read (they gave the status code 2) | `AWAITING REVIEW` (compiled; not yet in the game) | [cs03](cs03-partless-power-check.md) | `Telemachus/src/SystemHandlers.cs` (1), `Telemachus/src/TelemachusBehaviour.cs` (1) | F01, to offer |
| `cs02` | The read-only switch: `READONLY` in `config.xml`, on by default; every command (an action, or a plugin's entry) refused in `KSPAPI.ProcessAPIString`, from every page, socket and route; 403 on `/api/<key>` | `AWAITING REVIEW` (compiled; not yet in the game) | [cs02](cs02-read-only.md) | `Telemachus/src/KSPAPIBase.cs` (3), `Telemachus/src/TelemachusBehaviour.cs` (2), `Telemachus/src/APIRouteResponsibility.cs` (1), `README.md` (2), `frontend/public/config.xml` and `WebPages/WebPages/src/config.xml` (1 line each, no marker) | F08, to offer as a question (upstream's default would be off) |
| `cs01` | The schema's source paths cut to the project's own (`Telemachus/src/...`): the schema is served (`a.schema`), and an absolute path names the builder's user and folders | `AWAITING REVIEW` (the playing session's change, in its build since 2026-12-03) | [cs01](cs01-schema-source-path.md) | `Telemachus.DocGen/TelemetrySchemaGenerator.cs` (2) | F07, to offer |

## 2. Order

`cs02` goes in before or with `cs03`, never after it: `cs03` also brings back the flight group's commands in partless
mode (staging, abort, the throttle, SAS, the action groups), and only `cs02` keeps them refused (style guide sec. 2
item 4).

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | Written with `cs01` to `cs04` (Chris, form `Mac-1203-9fa5`). |
