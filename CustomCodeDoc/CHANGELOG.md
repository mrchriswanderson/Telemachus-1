---
name: changelog
description: The change log of our fork of Telemachus Reborn (TeaGuild/Telemachus-1) -- one entry per piece of work, newest first, added when the work starts and amended as it moves, with its status, the model that did it, and what was tried
metadata:
  status: current -- append-only
  owner: Chris
  written: 2026-12-03
---

# Change log

Append-only. **Newest first.** One entry per piece of work, added when the work starts and amended as it moves.

**Scope:** what this fork changes (`CustomCodeDoc/`, `CustomCodeBuildScripts/`, change sets), and every upstream
merge. Upstream's own change log is theirs (`cliff.toml`, from their commit messages).

**Status words** ([style-guide](style-guide.md) sec. 5): `IN PROGRESS`, `AWAITING REVIEW` (done and compiled,
**uncommitted**), `COMMITTED`, `LIVE-VERIFIED` (seen working in the game, with the record; a clean compile does not
earn it), `RETIRED`.

**Dates are Los Angeles time**: `TZ=America/Los_Angeles date +%F`.

---

## 2026-12-03 -- The fork set up: CustomCodeDoc, the build notes, cs01 to cs04

**Status:** `COMMITTED` (2026-12-03, Chris: "Check in and push all the code"), and parked: Telemachus is out of the
games. Compiled; was in both games from 2:27 and 2:45 PM to 4:59 PM. **Model:** Claude Opus 5.5
(`claude-opus-5-5`), in KSP AI Bridge's development session.

- **Chris** (form `Mac-1203-9fa5`): question 1, the live feed on real time: "Yes". Question 2: "A - This is just a
  viewing tool right now, so we do not want to allow command. So let us update the fork. Let us follow our style
  guide for changes like we documented here: [KSP AI Bridge's] CustomCodeDoc and create the same directories for
  [this fork]".
- **Before:** KSP AI Bridge's playing session built this fork on 2026-12-03 (`main` at `5ee78cb`, against KSP
  1.12.5's libraries) and installed it in the game, partless. Its `Player.log` shows it listening on every network
  the Mac has (F10), so its commands could be reached from the home network until cs02 is in. The first flight
  watched with it found F01 (partless values read 2) and F02 (the feed stops while the game is paused).
- **`CustomCodeDoc/`**: [README](README.md) (the index), [style-guide](style-guide.md) (from KSP AI Bridge's),
  [the change set register](change-sets/README.md), [upstream-tracking](upstream-tracking.md) (F01 to F10; drafts
  for F01 and F02), this change log. **`CustomCodeBuildScripts/`**: [README](../CustomCodeBuildScripts/README.md),
  the build against the player's game (no scripts yet).
- **[cs01](change-sets/cs01-schema-source-path.md)**, the schema's source paths cut to `Telemachus/src/...` (the
  playing session's change, now with markers).
- **[cs02](change-sets/cs02-read-only.md)**, the read-only switch: `READONLY` (default on) refuses every command in
  `KSPAPI.ProcessAPIString`; 403 on `/api/<key>`; the README's fork notice and "Read-only mode".
- **[cs03](change-sets/cs03-partless-power-check.md)**, partless mode's power check (F01); goes in with cs02, never
  before it.
- **[cs04](change-sets/cs04-feed-real-time.md)**, the live feed on `Time.unscaledTime` (F02).
- **Tried:** a build of all four in a work folder outside the clone (Mac, .NET SDK 11.0.100, against KSP 1.12.5's
  libraries): "Build succeeded", 0 errors, upstream's 4 warnings, none in our lines. All 954 `sourceFile` values in
  the schema start `Telemachus/src/`; no user or folder names of this Mac in the DLL (ASCII and UTF-16). **Not
  tried:** anything in the game; the web UI and Houston were not rebuilt (nothing of theirs changed).
- **Built and staged** by the playing session (2026-12-03, its usual way): 0 errors, 4 warnings, all eight game
  libraries from its copies; `Telemachus.dll` SHA-256 `25034ea5...`, with the new strings and no user or folder names;
  the schema's 477 entries all `Telemachus/src/...`, as before; the web UI rebuilt (byte-identical), Houston and mkon
  as before. `publish/GameData/Telemachus/` (375 files) and `publish/GameData.zip` (`88c71dd6...`): against the build
  in the game, only `Telemachus.dll`, `config.xml` (`READONLY` 1) and `README.md` differ. Its review of the diff
  found no command outside cs02's check. Its one note, an example path in the build README naming this Mac's folders,
  is fixed (`~/src/Telemachus-1`).
- **Installed** in the game 2026-12-03 2:27 PM, with the game stopped (Chris, form `Mac-1203-a5ac`, answer 2 "Yes";
  the playing session's "clear"): the three changed files copied from `publish/`; the install then matches `publish/`
  (375 files), checked by both sessions. With KSP AI Bridge's cs27 and LMP's client. At 2:45 PM (form
  `Mac-1203-b897`, answer 4 "Yes") also in the second game on this Mac, on port 8086 (`PORT` in its `config.xml`, the
  one difference from `publish/`), so both games' Telemachus run side by side.
- **Next:** the tries in each change set's sec. "How it was tried", once the game is started.
- **Parked** (2026-12-03, after the first two-player flights): Chris takes Telemachus out of both games ("I don't see
  any need for the Telemachus"; "I do not want to carry the overhead and issues of the telemachus"). KSP AI Bridge's
  own dashboard takes its place (KSP AI Bridge's cs28, a design in the backlog). This fork's work is kept as it is,
  committed (Chris, 2026-12-03: "Check in and push all the code"); set aside in each game's `_aside/Telemachus`.

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | The first entry committed and parked (Telemachus out of the games). |
| 2026-12-03 | Written, with the first entry. |
