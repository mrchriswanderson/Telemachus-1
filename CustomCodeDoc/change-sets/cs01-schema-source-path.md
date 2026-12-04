---
name: cs01-schema-source-path
description: Change set cs01 -- the API schema's source paths cut to the project's own -- the schema Telemachus serves (a.schema) named each entry's source file by its absolute path on the machine that built it; now from Telemachus/src/ on
metadata:
  status: current
  owner: Chris
  written: 2026-12-03
---

# cs01 -- The schema's source paths, cut to the project's own

| | |
| --- | --- |
| **Change set** | `cs01` |
| **Status** | `AWAITING REVIEW` (2026-12-03): made by KSP AI Bridge's playing session for its first build of this fork, in that build since; uncommitted |
| **Touches** | `Telemachus.DocGen/TelemetrySchemaGenerator.cs` (2 markers): a new `RelativeSource(path)`, and `SourceFile` set through it |
| **Upstream** | Finding F07 in [`upstream-tracking.md`](../upstream-tracking.md); to offer |

## 1. Why

The schema generator (`Telemachus.DocGen/`) writes, for every API entry, the file it is declared in
(`SourceFile`), taken from Roslyn's `SourceTree.FilePath`: the **absolute** path on the machine that builds it. The
schema goes into the DLL and Telemachus serves it to anyone who asks (`a.schema`), so a build made on a person's own
machine publishes that machine's user and folder names. The DLL's other paths are hidden by `PathMap` at build time
([`../../CustomCodeBuildScripts/README.md`](../../CustomCodeBuildScripts/README.md)); this one is a string the
generator writes, so `PathMap` does not reach it.

## 2. The change

`RelativeSource(path)` keeps the path from `Telemachus/src/` on (`Telemachus/src/VesselDataHandlers.cs`), or the file
name alone if the path has no `Telemachus/src/` in it. Backslashes become slashes first, so a Windows build gives the
same.

## 3. How it was tried

- 2026-12-03, the playing session's build (Mac, .NET SDK, against KSP 1.12.5's libraries), installed in the game:
  the DLL held none of the build machine's user or folder names.
- 2026-12-03, a build with `cs01` to `cs04` (the same way, in a work folder): 0 errors, upstream's 4 warnings. All 954
  `sourceFile` values in the schema start `Telemachus/src/`; the DLL holds none of the build machine's user or folder
  names, in ASCII or UTF-16.

## 4. What retires it

Upstream taking F07, or an equivalent fix, in a release we merge.

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | Written; the change itself made earlier the same day by the playing session, now with its markers. |
