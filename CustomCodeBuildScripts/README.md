---
name: custom-code-build-scripts
description: Our build notes for our fork of Telemachus Reborn -- building the plugin with the .NET SDK against the player's own KSP instead of the libraries committed in references/, the checks after a build (the libraries used, the warnings, no leaked paths), and staging it for the game. No scripts yet.
metadata:
  status: current
  owner: Chris
  written: 2026-12-03
---

# CustomCodeBuildScripts -- building our fork

**What this is.** How we build this fork's plugin on a Mac, against the player's own game, and check the result. The
steps are written out here; a script will follow when the steps settle (with our header and footer, style guide
sec. 8).

**What this is not.** Upstream's build is `dotnet build` with `Telemachus/AfterBuild.sh` (packaging) and its CI
(`.github/workflows/build.yml`); this changes neither. The web UI (`frontend/`) and Houston build as upstream
says.

## 1. What is needed

| | |
| --- | --- |
| **.NET SDK** | Any recent one (tried with 11.0.100). It fetches the NuGet packages: `WebSocketSharp` 1.0.3-rc11, `Microsoft.CodeAnalysis.CSharp` 4.3.0 (for the schema generator), `Microsoft.NETFramework.ReferenceAssemblies`. |
| **The game** | KSP 1.12.5. Its libraries are in `KSP.app/Contents/Resources/Data/Managed` (Mac) or `KSP_Data/Managed` (Windows, Linux). |
| **Deno 2** | Only for the web UI (`frontend/`, `deno task build`). |

## 2. The build

Set these first. `SP` is a work folder **outside** the clone:

```sh
T=<the clone>                     # e.g. ~/src/Telemachus-1
SP=<a work folder outside it>
M=<the game>/KSP.app/Contents/Resources/Data/Managed
```

1. **Copy the game's libraries out.** `references/` holds upstream's copies of eight game and Unity libraries, which do
   not match every game version. Leave them alone (a swap would show as changed tracked files, and a commit would put
   the game's files in this public fork); copy the game's own to the work folder:

   ```sh
   mkdir -p $SP/ksp-refs
   for f in $T/references/*.dll; do cp "$M/$(basename $f)" $SP/ksp-refs/; done
   ```

2. **Build**, with the game's copies searched before `references/`:

   ```sh
   cd $T
   NUGET_PACKAGES=$SP/nuget/packages NUGET_HTTP_CACHE_PATH=$SP/nuget/http-cache \
   NUGET_PLUGINS_CACHE_PATH=$SP/nuget/plugins DOTNET_CLI_HOME=$SP/dotnet-home \
   DOTNET_CLI_TELEMETRY_OPTOUT=1 DOTNET_NOLOGO=1 \
   dotnet build Telemachus/Telemachus.csproj -c Release --no-incremental -p:SkipPostBuild=true \
     "-p:PathMap=$T=/_/" \
     "-p:AssemblySearchPaths=\"{CandidateAssemblyFiles};$SP/ksp-refs/;{HintPathFromItem};{TargetFrameworkDirectory};{RawFileName}\"" \
     -v:d > $SP/build.log 2>&1
   ```

   - The `NUGET_*` and `DOTNET_CLI_HOME` variables keep NuGet's caches in the work folder.
   - `PathMap` hides the clone's path in the DLL.
   - `AssemblySearchPaths` puts the game's copies ahead of `references/`. `-p:ReferencePath=...` does not work (the
     .NET SDK leaves `$(ReferencePath)` out of its search order), and the list must be quoted inside the switch as
     above: semicolons escaped as `%3B` arrive as one long path and nothing is found.
   - `SkipPostBuild=true` skips `AfterBuild.sh`, which downloads Houston and mkon and stages `publish/`.
   - Where the NuGet restore hangs on a network with broken IPv6, add `DOTNET_SYSTEM_NET_DISABLEIPV6=1`.
   - To build without touching the clone's `bin/` and `obj/` (another session's build, say), copy `Telemachus/`,
     `Telemachus.DocGen/` and `references/` to the work folder (without `bin/` and `obj/`) and build the copy.

## 3. The checks

1. **It used the game's libraries:** every `Resolved file path` for `UnityEngine*` and `Assembly-CSharp*` is under
   `$SP/ksp-refs/`:

   ```sh
   grep -A1 "Resolved file path is" $SP/build.log | grep -E "UnityEngine|Assembly-CSharp"
   ```

2. **"Build succeeded", 0 errors, 4 warnings**, all upstream's (an obsolete `MessageEventArgs.Type`, an unused
   `statusString`, an obsolete `Part.RequestResource`, a never-set `updateEventArgs`). A new warning is ours to fix.
3. **No leaks:** the DLL (`Telemachus/bin/Release/Telemachus.dll`) holds none of the build machine's user or folder
   names, in ASCII or UTF-16, and every `sourceFile` in the schema starts `Telemachus/src/` (cs01):

   ```sh
   python3 -c "import sys; d=open(sys.argv[1],'rb').read(); print([w for w in sys.argv[2:] if w.encode() in d or w.encode('utf-16-le') in d])" \
     Telemachus/bin/Release/Telemachus.dll /Users/ /home/ "$USER"
   ```

   The answer must be `[]`.

## 4. Into the game

`Telemachus.dll` and `websocket-sharp.dll` go in `GameData/Telemachus/Plugins/`; the web UI's files and `config.xml`
in `GameData/Telemachus/Plugins/PluginData/Telemachus/`, as `AfterBuild.sh` stages them. Only at a game restart, with
the game stopped.

The web UI's `config.xml` **is** the plugin's settings file (the same folder), so copying the staged files writes the
template over the game's settings. Check `PARTLESS`, `IPADDRESS` and `READONLY` (cs02) after copying. The template's
`IPADDRESS` `-1` is not an address: the plugin logs "Invalid IP address in configuration file" and listens on every
network the machine has (F10). `127.0.0.1` keeps it to this machine.

## History

| Date | Change |
| --- | --- |
| 2026-12-03 | Written from KSP AI Bridge's playing session's first build of this fork and the development session's build of cs01 to cs04. |
