---
name: readme
description: The index of CustomCodeDoc/, our documentation for our fork of Telemachus Reborn (TeaGuild/Telemachus-1) -- why the fork exists, where the code lives, which document to open for what, and where the fork stands
metadata:
  status: current
  owner: Chris
  written: 2026-12-03
---

# CustomCodeDoc -- index

**What this is.** Our documentation for our fork of [Telemachus Reborn](https://github.com/TeaGuild/Telemachus-1), the
Kerbal Space Program 1 mod that serves a game's telemetry over HTTP and WebSocket, with web pages for it. It holds how
we work here, what the fork changes and why, and what we find and offer upstream. **Start with
[`style-guide.md`](style-guide.md).**

**What this is not.** The mod's own documentation is upstream's: the [README](../README.md) and `docs/`. We change
upstream's files only as change sets ([register](change-sets/README.md)).

> **RULE 0** (Chris, for all his projects): **an agent commits only when Chris asks for that commit in the current
> turn.** Pushing, merging, pull requests and anything filed upstream each need his yes too. Until then, work stays in
> the working tree, uncommitted, and the agent says what it touched.

## 1. Why the fork

We use Telemachus to **watch** a game that an AI flies with [KSP AI Bridge](https://github.com/mrchriswanderson/ksp-ai-bridge)
(our fork's change set `cs26`, remote view): the ship's numbers, the map and the camera in a browser, away from the
game's own screen. For that it must be a viewer only. Chris, 2026-12-03: "This is just a viewing tool right now, so we
do not want to allow command."

So the fork is upstream's Telemachus Reborn plus the few changes that use needs (a read-only switch first), and fixes
for the bugs we meet, each written up for upstream ([`upstream-tracking.md`](upstream-tracking.md)).

## 2. Where the code lives

| | |
| --- | --- |
| **Ours** | GitHub, `mrchriswanderson/Telemachus-1`, branch `main`. Remote `origin`. A GitHub fork of upstream. Cloned on Chris's Mac, beside KSP AI Bridge's clone. |
| **Upstream** | GitHub, [`TeaGuild/Telemachus-1`](https://github.com/TeaGuild/Telemachus-1), branch `main`; latest release 1.12.0 (`TelemachusReborn.version`). There is **no `upstream` remote yet**: add it fetch-only on the next session that needs it ([style-guide](style-guide.md) sec. 6). |
| **Licence** | MIT (upstream's [`LICENSE`](../LICENSE), Copyright (c) 2018 TeleIO). Our changes go under the same licence; keep the notice. Anything whose licence is in doubt stays out of this repository ([style-guide](style-guide.md) sec. 2 item 5). |
| **The game's libraries** | Never committed here. `references/` holds upstream's copies and stays as upstream has it; a build against the player's own game copies the game's libraries to a work folder outside the clone ([`../CustomCodeBuildScripts/README.md`](../CustomCodeBuildScripts/README.md)). |
| **Where we are** | 2026-12-03: our `main` is upstream's `main` (`5ee78cb`, 2026-06-03; upstream has not moved since), plus this folder, `CustomCodeBuildScripts/`, and change sets `cs01` to `cs04`, all uncommitted for Chris's review. Compiled; not yet in the game. |

## 3. The documents

| Document | Open it for |
| --- | --- |
| [`style-guide.md`](style-guide.md) | How we work here: the aim, our text and upstream's voice, code, building, change sets and markers, helping upstream |
| [`change-sets/README.md`](change-sets/README.md) | The register: every change to upstream's files, by number, with its status and the files it touches |
| [`upstream-tracking.md`](upstream-tracking.md) | Our findings for upstream, from "found" to "filed" to "in upstream" |
| [`CHANGELOG.md`](CHANGELOG.md) | What the fork has done, newest first, with each entry's status |
| [`../CustomCodeBuildScripts/README.md`](../CustomCodeBuildScripts/README.md) | Building the plugin against the player's own game, and the checks after it |

## 4. How the mod works, in a page

```
browser (web UI, Houston) --HTTP / WebSocket on port 8085--> Telemachus.dll inside KSP
```

- **The plugin** (`Telemachus/src/`, C#) starts a web server (websocket-sharp) when the game loads, on port 8085.
  `TelemachusBehaviour.cs` reads `PluginData/Telemachus/config.xml` and runs the server; each request goes to a
  responsibility: `DataLinkResponsibility` (`/telemachus/datalink`), `APIRouteResponsibility` (`/api/<key>`),
  `CameraResponsibility` (camera pictures), `IOPageResponsibility` (the web pages), and the WebSocket service
  (`KSPWebSocketService`, `/datalink`).
- **Every value and every command is an API entry** (`v.altitude`, `f.stage`, `t.quickLoad`), registered by a handler
  (`*DataLinkHandler`, `*Handlers.cs`) with the `TelemetryAPI` attribute or by hand. All of them are run through one
  method, `KSPAPI.ProcessAPIString` (`KSPAPIBase.cs`): that is where `cs02` refuses commands.
- **Commands** are entries marked as actions (`IsAction = true`, or registered as `ActionAPIEntry`); they are queued
  and run on the game's main thread.
- **The schema** (`a.schema`) is written into the DLL at build time by a source generator (`Telemachus.DocGen/`).
- **The web UI** (`frontend/`, Deno and Vite) and **Houston** (a separate project) are the pages that read it.

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | Written (Chris, form `Mac-1203-9fa5`: "Let us follow our style guide for changes ... and create the same directories" for this fork), with `cs01` to `cs04`. |
