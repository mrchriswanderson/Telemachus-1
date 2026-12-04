---
name: upstream-tracking
description: The ledger of our findings for upstream (TeaGuild/Telemachus-1) -- each one from "found" to "filed" to "in upstream", with the change set that fixes it here and the text drafted for upstream
metadata:
  status: current
  owner: Chris
  written: 2026-12-03
---

# Upstream tracking

**What this is.** Every finding of ours that upstream should hear of, from the day it is found until it is in a
release and in our `main`. Helping upstream is part of this fork's aim ([style-guide](style-guide.md) sec. 2 and
sec. 7).

**What this is not.** What our fork carries is the [change set register](change-sets/README.md).

| | |
| --- | --- |
| **Upstream** | [`TeaGuild/Telemachus-1`](https://github.com/TeaGuild/Telemachus-1), `main`; latest release 1.12.0 |
| **Last checked** | 2026-12-03: upstream's `main` at `5ee78cb` (2026-06-03), the same as ours (`git ls-remote`); every finding below is in it |
| **The rules** | Write a finding down at once; fix it here as a change set; check it against upstream's latest; draft in upstream's voice; **Chris decides and files** |

> **RULE 0 applies:** nothing is filed, commented or opened on GitHub without Chris's yes for that one item in the
> current turn. Reading GitHub's public pages needs no sign-in and no question.

## 1. Status words

| Status | Means |
| --- | --- |
| `FOUND` | Seen and written down here; not yet drafted |
| `DRAFTED` | Checked; the text is ready in sec. 3; waiting for Chris |
| `FILED` | Open upstream, as `TeaGuild/Telemachus-1#N` |
| `IN UPSTREAM` | In an upstream release; name it |
| `IN MAIN` | That release is merged into our `main`; the change set that carried it is retired |
| `NOT TAKEN` | Closed upstream without the change; say why |
| `DROPPED` | We decided not to offer it; say why |

## 2. The ledger

Newest first. Numbered `F01`, `F02`, ... in this fork (separate from KSP AI Bridge's); a number is never reused.

| # | Finding | Where | How seen | Fixed here | Status |
| --- | --- | --- | --- | --- | --- |
| F10 | **The shipped `config.xml` has `IPADDRESS` `-1`**, which is not an address: the plugin logs "Invalid IP address in configuration file, falling back to default" at every start and listens on every network the machine has. If that is meant, an empty value (or none) would say it without the warning; if not, `127.0.0.1` is the safer default. Ask. | `frontend/public/config.xml`, `WebPages/WebPages/src/config.xml`; `TelemachusBehaviour.readConfiguration` | `Player.log` of the first start, 2026-12-03 | -- (our game's setting is Chris's choice: LAN and Tailscale, cs26) | `FOUND` |
| F09 | A security finding, kept private until upstream has been told. The details are in Chris's private sessions repository (`ksp-ai-bridge-sessions`, `kspmod/telemachus-review.md` sec. 4). Upstream has no security policy, so how to tell them is Chris's question. | -- | Reading the code, 2026-12-03 | -- | `FOUND` |
| F08 | **A read-only switch** (a feature, offered as a question): `READONLY` in `config.xml` refuses every command, for people who use Telemachus to watch only. Upstream's default would be off. | `KSPAPIBase.cs` `ProcessAPIString` | Our need (Chris, 2026-12-03) | [cs02](change-sets/cs02-read-only.md) | `FOUND` |
| F07 | **The schema names the builder's folders**: each entry's `sourceFile` is the absolute path on the machine that built the DLL, and `a.schema` serves it. `PathMap` does not reach it (the generator writes it as a string). | `Telemachus.DocGen/TelemetrySchemaGenerator.cs` (`SourceFile = ...FilePath`) | The first build on this Mac, 2026-12-03 | [cs01](change-sets/cs01-schema-source-path.md) | `FOUND` |
| F06 | **A warning about websocket-sharp when the game loads** (`Player.log`), while the feed works. Most likely the order in which the game loads the two DLLs. To look at again before offering: perhaps only a note in the install guide. | Load time | The first start with Telemachus, 2026-12-03 | -- | `FOUND` |
| F05 | **The version is stale**: `a.version` answers `1.7.0.0`; `AssemblyInfo.cs` still says `1.7.0`, while the release is 1.12.0 (`TelemachusReborn.version`). Also in the 1.12.0 release's DLL. | `Telemachus/Properties/AssemblyInfo.cs` lines 35-36 | Reading `a.version`, 2026-12-03 | -- (not needed by us) | `FOUND` |
| F04 | **Commands registered by hand are not in the schema, and are not marked as actions**: the 49 `registerAPI(new ActionAPIEntry(...))` (`f.stage`, `f.setThrottle`, `t.quickLoad`, `mj.*`, ...) are missing from `a.schema` (the generator reads only the `TelemetryAPI` attribute), and their `isAction` is false (`ActionAPIEntry`'s constructor does not set it). | `DataLinkHandlerBase.cs` (`ActionAPIEntry`); `FlightControlHandlers.cs`, `NavigationHandlers.cs`, `MechJebDataLinkHandler.cs`, `VesselDataHandlers.cs` | Coding cs02; the schema of our build read, 2026-12-03 | cs02 checks the type as well as the flag; the schema not fixed | `FOUND` |
| F03 | **A status code in a value's place** (a question): when `partPaused()` is not 0, a gated value answers the code (1 paused, 2 no power, ...), which a client reads as the value (a throttle of 1). `null`, with the reason under `p.paused` (which exists), would not be misread. It changes what clients get, so ask first. | `DataLinkHandlerBase.cs` (`nullAPI`, `process`) | Houston's throttle reading 1 or 2, 2026-12-03 | -- | `FOUND` |
| F02 | **The live feed stops while the game is paused**, and runs fast under physics warp: the WebSocket's rate is timed by `Time.time`, the game clock. | `TelemachusBehaviour.cs` `Update`; `KSPWebSocketService.cs` `SendDataUpdate` | Houston frozen while the game was held, 2026-12-03 | [cs04](change-sets/cs04-feed-real-time.md) | `DRAFTED` |
| F01 | **Partless mode reads no gated value, and its gated commands do nothing**: `partPaused()` asks for an antenna's power and switch that partless mode does not have, so it is always 2 in flight. Since `96a4912` (2026-03-08); in 1.12.0. | `SystemHandlers.cs` `partPaused` | Houston's throttle reading 2, 2026-12-03 | [cs03](change-sets/cs03-partless-power-check.md) | `DRAFTED` |

## 3. Drafts for upstream

Written in upstream's voice. Nothing here has been filed.

### F01 -- Partless mode returns status 2 for gated values

> **Partless mode: gated values return 2 and gated actions do nothing**
>
> With `PARTLESS` set to 1, every value behind `partPaused()` (the `f.*` flight values, fly-by-wire, MechJeb, FAR,
> Kerbalism, landing) returns `2` in flight instead of its value, and their actions do nothing.
>
> `partPaused()` checks `TelemachusPowerDrain.IsAnyActive` and `IsAnyToggled` before `hasTelemachusPart`. Partless
> mode only sets `hasTelemachusPart`, and with no antenna on the vessel there is nothing active or toggled, so the
> result is always 2. It looks like this started with 96a4912 (per-instance antenna state, #9).
>
> Seen on KSP 1.12.5 (macOS), Telemachus Reborn built from `main` at 5ee78cb, partless: `f.throttle` read `2` in
> flight, `1` while paused.
>
> Fix: in partless mode, skip the antenna checks (after the pause check). A pull request is ready if you want it.

Note for Chris: the fix also makes the gated actions work again in partless mode. Say that in the pull request, so
upstream decides knowingly.

### F02 -- The WebSocket feed is timed by game time

> **WebSocket updates stop while the game is paused**
>
> `UpdateRequired` and `SendDataUpdate` use `Time.time`, which stops when the game is paused (`timeScale` 0) and runs
> faster under physics warp. So a client gets no updates at all while the game is paused (it cannot tell a paused game
> from a dropped link), and more than it asked for under physics warp.
>
> Using `Time.unscaledTime` in both places keeps the client's `rate` in real time. Seen on KSP 1.12.5 (macOS),
> `main` at 5ee78cb.

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | Written: F01 to F10; drafts for F01 and F02. |
