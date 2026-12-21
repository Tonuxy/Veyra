# Veyra 0.2.0

Veyra is an indentation-based scripting language for Windows 10 and 11 x64. Its C++20 interpreter reads UTF-8 scripts, builds a syntax tree and executes it directly. Native controls use Win32. HTML windows use Microsoft Edge WebView2.

[Language and AI code generation guide](LANGUAGE.md) · [Examples](examples) · [VS Code](extensions/vscode)

## First run

**Migrating from 0.1.0** — Indent control declarations and initial settings inside `ui.add:`, aligned with `window`. Keep `on` handlers outside the layout. See the [updated native example](examples/native/main.veyra).

From PowerShell in this directory with the release build present, run

```powershell
.\build\Release\veyra.exe --version
.\build\Release\veyra.exe run examples\hello\main.veyra
.\build\Release\veyra.exe run examples\native\main.veyra
.\build\Release\veyra.exe run examples\web\main.veyra
```

Close a window before starting the next example. HTML programs require the [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Console and native apps work without it. Only run scripts you trust. They execute with your account's permissions.

## Build from source

Install Visual Studio or Build Tools with **Desktop development with C++**, the Windows SDK, and CMake 3.24 or newer. In a developer PowerShell use the generator for your installed Visual Studio. This machine uses VS 2026.

```powershell
cmake -S . -B build -G "Visual Studio 18 2026" -A x64
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

For VS 2022 substitute `Visual Studio 17 2022`. CMake downloads the pinned Microsoft.Web.WebView2 SDK from NuGet on first configure and checks its SHA-256. The static loader and MSVC runtime link into veyra.exe. The SDK's LICENSE.txt and NOTICE.txt are in vendor after extraction. Tests cover the lexer, syntax tree, execution, CLI, controls, WebView2 messages and project packaging. Desktop tests briefly show windows. Add `-LE desktop` for a headless run.

## Windows setup EXE

Run **dist/Veyra-Setup-0.2.0-x64.exe** on Windows 10/11 x64. Setup installs the CLI under %LOCALAPPDATA%\Programs\Veyra, adds the folder to your user PATH, registers .veyra scripts and includes the guide, examples and VSIX. Close all terminal windows and open PowerShell from Start, then run `veyra --version`. No separate registration command is needed. The Start menu includes a Veyra folder shortcut. Install the optional VSIX from that folder in VS Code.

The CLI works offline. If WebView2 is missing, setup runs Microsoft's bootstrapper, which needs internet access for HTML support. The Veyra installer is unsigned. Remove it through Windows Settings → Apps → Installed apps. Windows may preserve an explicit file association choice.

To rebuild the runtime installer after building the release executable and extension, run `.\installer\build.ps1`. It fetches Inno Setup 6.7.3 and the signed Microsoft bootstrapper. Check Inno Setup licensing before commercial use. For isolated verification, compile with `.\vendor\inno\tools\ISCC.exe /DTestMode /Obuild /FSetupTest installer\Veyra.iss` then run `.\tests\installer.ps1`.

## Manual installation without setup

Copy veyra.exe into a stable directory. To opt into per-user PATH and Explorer integration, run that copy with `register` once. For example, from the project root

```powershell
$bin = Join-Path $env:LOCALAPPDATA 'Programs\Veyra'
New-Item -ItemType Directory -Force $bin | Out-Null
Copy-Item .\build\Release\veyra.exe $bin
& "$bin\veyra.exe" register
```

Open a new terminal and try `veyra --help`. Registration sets the default value for HKCU\Software\Classes\.veyra to Veyra.Script and creates the matching ProgID with an embedded white V icon and quoted open command. Windows may preserve an existing user choice. In that case select Veyra in **Open with**. Console windows launched from Explorer close when execution ends. Run from PowerShell to retain output.

To undo registration, remove the Veyra folder entry from your user Path, restore your previous .veyra default, and remove HKCU\Software\Classes\Veyra.Script. Remove the .veyra default registry value only if it still refers to Veyra.Script. Then remove the copied executable.

## Editor

Use **Extensions → Install from VSIX** with `build/Veyra.vsix`. Alternatively open `extensions/vscode` as an extension development project. Configure the absolute path under **Veyra › Executable** if the runtime is outside PATH. In a trusted workspace the extension checks saved documents using the parser and runs them as VS Code process tasks. Select the Veyra file icon theme separately. Repackage with `npx @vscode/vsce package --allow-missing-repository --skip-license --no-dependencies --out ../../build/Veyra.vsix` in extensions/vscode.

## Distribute a project

Use a dedicated project directory with main.veyra at its root. Review the files for secrets before packaging. The builder includes regular files recursively, skipping .git, .env, dist, build, node_modules, reparse points and the active runtime. Other hidden files can be included. Assets and scripts are readable. The installer is unsigned.

```powershell
Set-Location examples\native
veyra build installer windows
veyra build installer linux
```

Windows output is dist/setup.exe. Rename it to your app name before distribution. It asks before extracting into a new folder under %LOCALAPPDATA%\Programs\VeyraApps named after the installer. Run.cmd starts the bundled runtime. For automation use `setup.exe --extract "C:\some new folder"`. Remove the extracted folder to uninstall. Installed projects use their own runtime and leave PATH and file associations alone. Distribute the WebView2 runtime requirement with HTML apps.

Linux output is dist/install.sh. Run `sh dist/install.sh` with 64-bit Wine, winepath and GNU core utilities installed. It unpacks the same Windows application under ~/.local/share and prints the run.sh path. This target is experimental. Wine execution and WebView2 compatibility are unverified. Prefer console scripts for this target.

## Source map

* include/core.hpp defines tokens, syntax nodes, values and VM interfaces.
* src/lexer and src/parser handle scanning, indentation and expression precedence.
* src/interpreter and src/runtime execute blocks and implement value operations.
* src/modules provides console, OS, Files, Network and dispatch to the desktop host.
* src/ui owns native components, layout and queued events.
* src/windows hosts WebView2 and implements per-user Windows registration.
* src/main.cpp handles CLI entry and cancellation. src/cli implements packaging.
* tests contains C++ and CTest integration tests.


