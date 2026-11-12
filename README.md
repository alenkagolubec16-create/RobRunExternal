# RobRun

RobRun is a Windows x64 external overlay for the Unity IL2CPP game `ROB RUN.exe`.
It reads the target process through a small kernel transport and draws an
independent transparent overlay with Direct3D 11, Direct2D, and DirectComposition.
The settings interface is hosted in WebView2 and compiled into the executable as
a resource.

The project is intended for private testing and research on systems and game
instances you own. It does not include anti-cheat bypasses, process hiding, or
telemetry, and it makes no claim about suitability for any online service.

## Features

- Player ESP: boxes, skeletons, head markers, names, distance, armor, weapon,
  crouch and health labels, clan and police coloring.
- Character and vehicle chams rendered from embedded mesh data.
- Aim assistance with configurable bone, field of view, smoothing, range,
  target filters, and optional line-of-sight checks.
- Loot, container, door, dropped-item, and vehicle marker tracking.
- Radar with world-space orientation.
- Embedded settings page with persistent configuration.

## Requirements

| Component | Requirement |
|---|---|
| Operating system | Windows 10 or Windows 11, x64 |
| Runtime | Microsoft Edge WebView2 Runtime |
| Privileges | Administrator (the overlay and mapper request elevation) |
| Build | Visual Studio 2019, 2022, or 2026 with the C++ workload |
| Driver build | Windows Driver Kit (WDK) 10 |
| Offset tools | Python 3 (only when regenerating offset headers) |

The overlay and mapper are built with the MSVC toolset and the Windows SDK.
The driver is built with the same compiler plus WDK kernel headers and libraries.
`build.ps1` discovers the installed toolchain automatically through `vswhere`.

## Quick start

From the repository root:

```powershell
.\build.cmd -Target All -Deploy
```

This produces the runtime package in `dist/`:

```text
dist/
  RobRun.exe
  RobRun.sys
  RobRunMapper.exe
  WebView2Loader.dll
  run.cmd
  map-driver.cmd
```

Start the game, map the driver, then start the overlay:

```powershell
cd dist
.\map-driver.cmd
.\run.cmd
```

The mapper loads `RobRun.sys` beside itself by default. An explicit payload path
may be passed instead:

```powershell
.\RobRunMapper.exe D:\path\to\RobRun.sys
```

The mapped driver stays resident until Windows restarts. `map-driver.cmd` only
maps it; it does not install a service or create a persistent autostart entry.

## Hotkeys

| Key | Action |
|---|---|
| `F1` / `Ctrl+F1` | Show or hide the settings menu |
| `Insert` / `Ctrl+Insert` | Toggle the overlay master switch |
| `End` / `Ctrl+End` | Exit the overlay |

The menu also closes with `Esc`. Hotkeys are delivered through the registered
hotkey, Raw Input, a low-level keyboard hook, and a polled fallback so they keep
working while the game has focus.

## Configuration

Settings are stored in `%APPDATA%\RobRun\RobRun.ini`. If a `RobRun.ini` file is
placed beside `RobRun.exe`, that portable file takes precedence. Writes use a
temporary file followed by an atomic replace.

The menu provides Save and Load actions. Values are validated against the schema
in `src/overlay/menu_bridge.h`; out-of-range values are clamped on load.

## Repository layout

```text
src/overlay/        overlay executable and settings UI
src/driver/         kernel transport (RobRun.sys)
src/mapper/         vendored kdmapper plus the RobRun mapper entry point
src/shared/         IOCTL and request ABI shared by overlay and driver
resources/          menu HTML, manifests, icons, and version resources
third_party/        vendored WebView2 SDK
tools/              offset generation and audit scripts
offsets/            generated offset reports and rig metadata
docs/               architecture, offsets, and troubleshooting notes
scripts/            release launchers
build/              generated build output (ignored)
dist/               assembled runtime package (ignored)
```

## Documentation

- [BUILD.md](BUILD.md) - toolchain, targets, and build troubleshooting.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) - process, thread, and IOCTL flow.
- [docs/OFFSETS.md](docs/OFFSETS.md) - offset provenance and regeneration.
- [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) - runtime and build issues.
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) - vendored components and hashes.

## Limitations

- Offset headers describe one game snapshot. A game update can invalidate class,
  field, and method offsets without breaking the build.
- The driver is manually mapped and has no unload lifecycle. Restart Windows to
  remove it completely.
- The overlay requires the game process to be running before it starts.
- Remote player names and health are only shown when the game replicates them.
- WebView2 Runtime is a separate Microsoft component and is not bundled.
- The project does not attempt to evade anti-cheat or endpoint protection.
