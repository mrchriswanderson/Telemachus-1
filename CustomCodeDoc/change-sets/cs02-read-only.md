---
name: cs02-read-only
description: Change set cs02 -- the read-only switch -- READONLY in config.xml, on by default in this fork; every command (an action, or a plugin's entry) refused in KSPAPI.ProcessAPIString, the one method every page, socket and route goes through, so Telemachus is a viewer only
metadata:
  status: current
  owner: Chris
  written: 2026-12-03
---

# cs02 -- The read-only switch

| | |
| --- | --- |
| **Change set** | `cs02` |
| **Status** | `AWAITING REVIEW` (2026-12-03): coded, compiled (0 errors, upstream's 4 warnings); uncommitted; not yet in the game |
| **Touches** | `Telemachus/src/KSPAPIBase.cs` (3 markers: the check, the check for a plugin's entries, `CommandRefused`); `Telemachus/src/TelemachusBehaviour.cs` (2: `ReadOnly`, reading `READONLY`); `Telemachus/src/APIRouteResponsibility.cs` (1: 403); `README.md` (2: the fork notice, "Read-only mode"); `frontend/public/config.xml` and `WebPages/WebPages/src/config.xml` (the line `<int name="READONLY">1</int>`, no marker: style guide sec. 6) |
| **Upstream** | F08 in [`upstream-tracking.md`](../upstream-tracking.md): to offer as a question, with upstream's default off |
| **Related** | KSP AI Bridge's change set `cs26` (remote view), item a; [cs03](cs03-partless-power-check.md), which must not go in before this one |

## 1. Why (Chris, 2026-12-03)

Form `Mac-1203-9fa5`, question 2, answer "A": "This is just a viewing tool right now, so we do not want to allow
command. So let us update the fork."

We watch a game that an AI flies with KSP AI Bridge. A command from a page (staging, the throttle, time warp,
quickload, a revert) would act behind the AI's back, and the AI would fly on from a state it did not make. A viewer
needs every value and picture, and no command.

## 2. What counts as a command

| Kind | How it is registered | Refused |
| --- | --- | --- |
| An entry marked as an action | `[TelemetryAPI(..., IsAction = true)]`: wrapped as `ActionAPIEntry`, `isAction` true (the maneuver-node, target, fly-by-wire, trim and SAS-mode commands, the mods' commands) | Yes |
| An action registered by hand | `registerAPI(new ActionAPIEntry(...))`, 49 of them (2026-12-03): `f.stage`, `f.setThrottle`, `f.throttleUp` and the like, `f.sas`, `f.rcs`, `f.light`, `f.gear`, `f.brake`, `f.abort`, `f.ag1` to `f.ag10`, `t.timeWarp`, `t.pause`, `t.unpause`, `t.quickSave`, `t.quickLoad`, `t.revertToLaunch`, `t.revertToEditor`, `m.enterMapView` and the like, MechJeb's `mj.*`, and three in `VesselDataHandlers.cs`. Their `isAction` stays false (F04), so the check asks the type too | Yes |
| A plugin's entry | Another mod's handler, through `PluginManager.GetAPIDelegate`. Its entries do not say which are commands | Yes, all of them |
| A value | Everything else (`v.altitude`, `p.paused`, `a.api`, `a.schema`, ...) | No |
| A camera picture | `CameraResponsibility`, not an API entry | No (it only renders) |

A scan of the entries' names on 2026-12-03 (`set`, `toggle`, `update`, `remove`, `delete`, `clear`, `deploy`,
`warp`, `create`) found no command left unmarked. One added later without `IsAction` would get through, so after an upstream merge
check both lists: the schema's `isAction` entries, and every `new ActionAPIEntry` in the code (the schema leaves those
out, F04).

## 3. The change

- **The setting.** `READONLY` in the plugin's `config.xml` (in the game: `GameData/Telemachus/Plugins/PluginData/Telemachus/config.xml`).
  `1`, or no `READONLY` at all, is read-only; `0` allows commands, as upstream does. Read with the rest of the
  config when the server starts (`readConfiguration`), and logged as `Read only:True`. Until then `ReadOnly` is true,
  so no command can run before the setting is known.
- **The check** is in `KSPAPI.ProcessAPIString` (`KSPAPIBase.cs`), right after the entry is found and before anything
  runs it. Every way in uses that method: the data link (`/telemachus/datalink`, GET and POST), the REST routes
  (`/api/<key>`), and the WebSocket (subscriptions and `run`). One place, so no page, socket or route gets round it.
  A plugin's entry is refused in the same method, before its delegate is called.
- **What a refused command answers.** `CommandRefused` (an `InvalidOperationException`) with `Cannot run <key>;
  Telemachus is read-only (READONLY in config.xml)`:
  - the data link and the WebSocket: under `errors`, keyed by the API string. Both report errors with
    `ToString()`, so `CommandRefused` gives its message alone, with no stack trace;
  - `/api/<key>`: HTTP 403, `{"error": "Cannot run ..."}` (upstream answers any other failure with 500).
- **The templates.** Both `config.xml` templates (the web UI's and the old web pages') gain
  `<int name="READONLY">1</int>`, so the setting can be seen and changed. A config already installed without the line
  is read-only too.
- **The README** says the fork is read-only by default, and how to change it.

The web pages keep their buttons; pressing one gets the refusal. Hiding them is not part of this change.

## 4. Differences from the design (KSP AI Bridge `cs26`, item a)

The design said "read-only by default when AI Bridge is installed". The change is simpler: **read-only by default,
always**, in this fork. It does not look for another mod, and the fork is only used to watch. For upstream the
default would be off (F08), so that nobody's setup changes.

## 5. How it was tried

- 2026-12-03 (Mac, .NET SDK, against KSP 1.12.5's libraries, in a work folder outside the clone): 0 errors and
  upstream's 4 warnings (none in the changed lines). The DLL holds the new strings and none of the build machine's
  user or folder names.
- **Not tried in the game yet.** To try it, at the next game restart with this build: the log shows `Read only:True`;
  `/api/v.altitude` answers a number; `/api/f.stage` answers 403 with the message and the craft does not stage; a
  WebSocket `run` of `t.pause` gives the message under `errors` and the game does not pause; with `READONLY` 0,
  `f.stage` stages again (in a test save).

## 6. What retires it

Upstream taking F08 (our `config.xml` then keeps `1`), or Chris deciding the fork may command.

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | Written and coded (Chris, form `Mac-1203-9fa5`, answer 2 "A"); compiled. |
