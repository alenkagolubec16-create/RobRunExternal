# Building RobRun

All commands run from the repository root in Windows PowerShell or `cmd.exe`.
The build script initializes the MSVC environment itself; a Developer PowerShell
is not required.

## Prerequisites

| Component | Required |
|---|---|
| Visual Studio | 2019, 2022, or 2026 with the x64 C++ workload |
| Windows SDK | Installed with the C++ workload |
| WDK | Windows Driver Kit 10 for the driver target |
| PowerShell | Windows PowerShell 5.1 or PowerShell 7 |
| WebView2 | Microsoft Edge WebView2 Runtime (runtime only, not a build input) |
| Python 3 | Only for the offset tools |

`vswhere.exe` is used to locate Visual Studio, including prerelease and Build
Tools installations. The driver target searches `Windows Kits\10\Include` for
the newest version that contains `km\ntddk.h` and matching x64 kernel libraries.

## Build commands

```powershell
# Build everything in Release
.\build.cmd

# Equivalent PowerShell entry point
.\build.ps1 -Configuration Release -Target All

# Build one component
.\build.ps1 -Target Overlay
.\build.ps1 -Target Driver
.\build.ps1 -Target Mapper

# Clean build and assemble dist/
.\build.ps1 -Clean -Deploy

# Debug build (overlay and driver; mapper uses the Debug configuration)
.\build.ps1 -Configuration Debug -Target All
```

`build.cmd` forwards all arguments to `build.ps1`. If PowerShell execution policy
blocks the script, invoke it with:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

## Targets and outputs

| Target | Output | Notes |
|---|---|---|
| `Overlay` | `build/overlay/RobRun.exe` | Embeds `resources/menu.html`, manifest, and version resource |
| `Overlay` | `build/overlay/WebView2Loader.dll` | Copied from the vendored SDK |
| `Driver` | `build/driver/RobRun.sys` | Kernel transport, version resource embedded |
| `Mapper` | `build/mapper/RobRunMapper.exe` | x64 only, default platform toolset |
| `-Deploy` | `dist/` | Runtime files and `run.cmd` / `map-driver.cmd` |

The overlay links the static C/C++ runtime. `WebView2Loader.dll` must stay beside
`RobRun.exe`; the WebView2 Runtime is installed system-wide by Microsoft Edge.
The menu HTML is embedded, so no loose HTML file is needed at runtime.

The mapper project is x64-only and uses `$(DefaultPlatformToolset)`, which lets
the same project build with VS 2019, 2022, or 2026. It writes to
`build/mapper/` through project-relative output paths.

## Driver build details

The driver target compiles `src/driver/robrun_drv.c` with `/kernel`, includes
the selected WDK kernel headers, and links against `ntoskrnl.lib`, `hal.lib`,
and `wdmsec.lib`. The build does not install or load the driver. Mapping is a
separate step performed by `RobRunMapper.exe`.

## Offset headers

`src/overlay/robrun_offsets.h` and `src/overlay/robrun_sdk_offsets.h` are
generated and committed so a normal build needs no Python or game files. The
tools and their inputs are described in [docs/OFFSETS.md](docs/OFFSETS.md).

## Mapper

`src/mapper/kdmapper` is a locally trimmed copy of kdmapper. It embeds the
vulnerable Intel signed driver used to bootstrap kernel code, then maps the
payload passed on the command line (default: `RobRun.sys` beside the mapper).
See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for provenance and hashes.

Build the mapper through the solution or the root script:

```powershell
.\build.ps1 -Target Mapper
```

Direct MSBuild invocation is also supported:

```powershell
MSBuild .\src\mapper\kdmapper.sln /m /p:Configuration=Release /p:Platform=x64
```

## Build troubleshooting

| Symptom | Check |
|---|---|
| `vswhere.exe not found` | Install Visual Studio with the C++ workload |
| `vcvars64.bat` missing | Install the x64 C++ build tools |
| `ntddk.h` missing | Install the WDK and the matching Windows SDK |
| `MSB8020` platform toolset | The project now uses the default toolset; update Visual Studio or install the requested toolset |
| `WebView2.h` missing | Restore `third_party/webview2/include` |
| `WebView2Loader.dll.lib` missing | Restore the x64 files under `third_party/webview2/lib` |
| Link errors for `d3d11.lib` or `dcomp.lib` | Install the Windows SDK desktop libraries |
| Mapper output missing | Confirm the build used `Release|x64` and inspect `build/mapper/` |

A successful build verifies source and link compatibility only. It does not
verify live-game offsets or the behavior of a mapped kernel driver.
