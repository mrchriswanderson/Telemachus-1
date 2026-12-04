---
name: style-guide
description: The style guide for our fork of Telemachus Reborn (TeaGuild/Telemachus-1) -- how this fork follows upstream and changes as little as it can, how we write our own documents and match upstream's voice and code when we touch theirs, how changes are built, tried in the game and recorded as change sets, and how we help upstream. Read it before any work in this repository.
metadata:
  status: current -- a living document; review and extend it
  owner: Chris
  written: 2026-12-03
---

# Style guide -- Telemachus Reborn (our fork)

**What this is.** The rules for working in this repository, our fork of Telemachus Reborn. Give it to an agent at the
start of the work: **"read `CustomCodeDoc/style-guide.md` and follow it"**. It is the style guide of our fork of KSP AI
Bridge ([`CustomCodeDoc/style-guide.md`](https://github.com/mrchriswanderson/ksp-ai-bridge/blob/main/CustomCodeDoc/style-guide.md)
in `mrchriswanderson/ksp-ai-bridge`), applied to this project; sec. 0 says what differs.

**What this is not.** It does not describe the mod: upstream's [README](../README.md) and `docs/` do. The index is
[`README.md`](README.md).

| | |
| --- | --- |
| **The aim** (Chris, 2026-12-03) | "This is just a viewing tool right now, so we do not want to allow command. So let us update the fork. Let us follow our style guide for changes like we documented here" (KSP AI Bridge's `CustomCodeDoc/`) |
| **Parent guide** | KSP AI Bridge's style guide (above); its generic baseline is Chris's house style |
| **Upstream** | [`TeaGuild/Telemachus-1`](https://github.com/TeaGuild/Telemachus-1) on GitHub, branch `main` |
| **Ours** | `mrchriswanderson/Telemachus-1` on GitHub (remote `origin`), a GitHub fork of upstream |

## 0. How this guide relates to KSP AI Bridge's

| Parent guide | Here | Why |
| --- | --- | --- |
| sec. 1: working with Chris (RULE 0, forms, answers) | **Applies as written.** | The same operator and the same sessions |
| sec. 2: follow upstream, change only as needed | Applies (sec. 2 here). | -- |
| sec. 3: our text in ASCII; upstream's voice when we write for upstream | Applies, with Telemachus's voice (sec. 3 here). | Each upstream writes its own way |
| sec. 4: code | Replaced by sec. 4 here. | C# 12 with the .NET SDK and NuGet, a web UI in TypeScript |
| sec. 5: building and trying | Replaced by sec. 5 here and [`../CustomCodeBuildScripts/README.md`](../CustomCodeBuildScripts/README.md). | -- |
| sec. 6: change sets, markers, branches | Applies (sec. 6 here), with XML. | -- |
| sec. 7: helping upstream | Applies (sec. 7 here). | -- |
| sec. 8: headers and footers on files we create | Applies as written. | -- |
| The wikis, the hot-swap, `bridge_check.py` | **Not used.** | Telemachus has none of them |

## 1. Working with Chris

As the parent guide's sec. 1. In short:

1. **RULE 0.** Commit only when Chris asks for that commit in the current turn. Push, merge, pull requests and filing
   upstream each need their own yes. Leave everything uncommitted for his review and say what changed.
2. **The game is shared.** The game this fork is built for is the one KSP AI Bridge's sessions fly. Nothing is
   installed into it while it runs; an install waits for a game restart that Chris agrees to, and for the playing
   session's "clear".
3. **Never commit the game's files** (its DLLs, its `Managed` folder, anything copied from it) into this public fork.
4. **Private things stay private** (sec. 2 item 5).

## 2. The fork's aim: follow upstream, change only as needed, help make it better

1. **Upstream is the product.** Our `main` is upstream's `main`, plus `CustomCodeDoc/`, `CustomCodeBuildScripts/`, and
   only the change sets we need.
2. **Every change to an upstream file is a change set** (sec. 6), and every change set is a candidate for upstream
   (sec. 7). The best change set is one upstream takes, so we can retire it.
3. **A bug we meet is fixed here too, as a change set, and written up for upstream** (Chris, 2026-12-03, for KSP AI
   Bridge, and the same here: "we want to fix any issues we see and document for the upstream as a rule").
4. **A viewer first.** Commands stay refused by default (`cs02`) for as long as Chris uses the fork to watch. A change
   that would let a page change the game goes in with the read-only switch or after it, never before (`cs03` is the
   example).
5. **Licensing and privacy.** This repository is public:
   - anything whose licence is in doubt (the game's own files, anything copied from the game's code) and our notes on
     licensing questions stay out of it;
   - so does a weakness found in someone else's project, until that project has been told: here only that it exists
     and where the details are (`upstream-tracking.md`);
   - so do names, accounts and anything from Chris's machine (addresses, logs, and its folder names: an example path
     is neutral, `~/src/Telemachus-1`, as cs01 keeps them out of the DLL). The details go in Chris's private sessions repository (`ksp-ai-bridge-sessions`), written there by the
     playing session.

## 3. Writing: our voice, and upstream's

- **Our text** (`CustomCodeDoc/`, `CustomCodeBuildScripts/`, our commit messages) is **ASCII**: `--` for a dash, `->`
  for an arrow, `sec. 4.2` for a section. Plain words; say what was tried, where, when, with what result, in numbers,
  and what was not tried.
- **Upstream's voice**, for anything that may go upstream (a comment in their file, a README section, an issue, a pull
  request): short, technical, second person in the docs ("you"), an em dash in the README's lists, British "behaviour"
  as their README has it. Their commit messages are Conventional Commits, `fix(frontend): use d3 v7 (v3 crashes under
  ESM bundling)`, and `cliff.toml` builds their change log from them: a pull request's commit is written that way.
- **Upstream's text keeps its own characters** (the em dash, the arrow in comments); we never convert theirs.

## 4. Code: match upstream, file by file

| | |
| --- | --- |
| **The plugin** (`Telemachus/`) | C# 12 (`LangVersion` 12), `net472`, built with the .NET SDK (`dotnet build`), against the game's libraries. NuGet: `WebSocketSharp` 1.0.3-rc11. Four-space indents, braces on their own lines, target-typed `new()`, `var` where the type is plain. |
| **Names** | Types and public members `PascalCase`; older code has `camelCase` methods (`partPaused`, `readConfiguration`): keep a file's own style. |
| **API entries** | A value or command is a method with `[TelemetryAPI("key", "Description", Category = ..., ReturnType = ...)]`; a command adds `IsAction = true`. Older ones are registered by hand with `registerAPI(new ActionAPIEntry(...))`. |
| **The schema generator** (`Telemachus.DocGen/`) | `netstandard2.0`, a Roslyn source generator; it reads the attributes, so an entry registered by hand is not in the schema. |
| **The web UI** (`frontend/`) | Deno 2 and Vite, TypeScript; `deno task build`, `deno task mock` (a mock server, no game needed). |
| **Comments** | `//` comments say why. Our marker goes on the line above a change (sec. 6). |

## 5. Building, trying and recording

1. **Compile** after every change: [`../CustomCodeBuildScripts/README.md`](../CustomCodeBuildScripts/README.md). Expect
   0 errors and upstream's 4 warnings; a new warning is ours to fix.
2. **Check the DLL for leaks** before it goes anywhere: no user or folder names of the machine that built it.
3. **Try it in the game**, the smallest test that shows the change, at a game restart Chris agrees to.
4. **Record it**: the change set's document (how it was tried, with numbers), the [register](change-sets/README.md),
   the [CHANGELOG](CHANGELOG.md).

Status words, as the parent guide's sec. 5.3:

| Status | Means here |
| --- | --- |
| `IN PROGRESS` | Being worked on now |
| `AWAITING REVIEW` | Done, compiled, uncommitted; Chris reviews and commits |
| `COMMITTED` | On our branch |
| `LIVE-VERIFIED` | **Seen working in the game**, with the record. A clean compile does not earn it. |
| `RETIRED` | Removed on purpose (a change set upstream took, for one) |

## 6. Change sets, markers and branches

- **Remotes.** `origin` is ours. `upstream` is `https://github.com/TeaGuild/Telemachus-1.git`, **fetch only**; not
  added yet. To add it: `git remote add upstream https://github.com/TeaGuild/Telemachus-1.git` and `git remote set-url
  --push upstream DISABLE`. Nothing of ours goes upstream except as a pull request (sec. 7).
- **Each change set** has a document `change-sets/csNN-<slug>.md`, a row in the [register](change-sets/README.md), a
  CHANGELOG entry, and markers:

  | File | Marker |
  | --- | --- |
  | C# | `// FORK: cs01 -- CustomCodeDoc/change-sets/cs01-<slug>.md` |
  | Markdown | `<!-- FORK: cs01 -- CustomCodeDoc/change-sets/cs01-<slug>.md -->` (the page does not show it) |
  | TypeScript, JavaScript | `// FORK: cs01 -- ...` |
  | Shell | `# FORK: cs01 -- ...` |
  | `config.xml` (the plugin's settings) | **None.** The file is read and written by the game's `PluginConfiguration`, which keeps no comments. The change set's document lists the line instead. |

  A marker sits on the line above the changed lines and always starts `FORK: csNN`. Numbers are two digits, never
  reused, and separate from KSP AI Bridge's.
- **Markers never go upstream.** A branch offered upstream is made from `upstream/main` with the change alone.
- **Branches:**

  | Branch | For |
  | --- | --- |
  | `main` | Upstream's `main`, `CustomCode*`, and our change sets |
  | `cs/<NN>-<slug>` | Work on a change set |
  | `upstream-pr/<slug>` | A change offered upstream: from `upstream/main`, in upstream's style, no markers, nothing from `CustomCode*` |

- **Never squash an upstream merge**; merge with `--no-ff` so upstream's commits keep their identity. Check every
  upstream merge against the register: each row names the files it could collide in.

## 7. Helping upstream: findings, issues and pull requests

1. **Write a finding down when you find it**, as a row in [`upstream-tracking.md`](upstream-tracking.md): what,
   where (file and line), how it was seen, the evidence. Then fix it here, as a change set, and say which.
2. **Check it before offering it**, against upstream's latest `main` and its open issues.
3. **Draft the text in the ledger**, in upstream's voice (sec. 3). A pull request is small, does one thing, compiles,
   and says how it was tried.
4. **Chris decides what is filed, and files it** (or says "file it" for that one item). Writing to GitHub is never
   done without his yes in the current turn.
5. **Write upstream's numbers in full**: `TeaGuild/Telemachus-1#9`, never a bare `#9`.
6. **A security weakness** is reported to upstream privately first if they offer a way (a security policy); the
   details stay out of this repository until then (sec. 2 item 5).

## 8. Files we create

As the parent guide's sec. 8: every file we create carries our header and footer, whatever its language. Markdown has
front matter (`name`, `description`, `metadata`: `status`, `owner`, `written`) and a `## History` table at the end,
newest first. Scripts have the `#` block header (Project, Repo, File, Version, Changed, Notes) and a change log footer,
oldest first, with the time from `date`. Upstream's files never get them: a change there carries a marker.

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | Written from KSP AI Bridge's style guide (Chris, form `Mac-1203-9fa5`). |
