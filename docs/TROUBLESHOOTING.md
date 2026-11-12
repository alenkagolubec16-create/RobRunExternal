# Troubleshooting

## The overlay says the game is not running

`RobRun.exe` looks for `ROB RUN.exe` by name. Start the game first and confirm
the process is not running under a different executable name. The overlay also
requires the same elevation level as the mapper; both request Administrator.

## "The kernel backend is unavailable"

The overlay could not open `\\.\RobRun` or read its request key.

1. Map the driver with `RobRunMapper.exe` (or `map-driver.cmd`) before starting
   the overlay.
2. Confirm `RobRun.sys` matches the current `RobRun.exe` build. The IOCTL layout
   is shared, but a stale driver may use an older contract.
3. If a previous mapped driver is still resident, reboot Windows and map the
   current build. `RR_IO_DETACH` removes the symbolic link but does not unmap the
   image.
4. Check that `HKLM\SYSTEM\RobRun\RingToken` exists after mapping. The driver
   publishes it at boot scope; a missing value means the driver did not
   initialize.

## The mapper fails to load the bootstrap driver

The mapper uses a signed vulnerable Intel driver to bootstrap kernel code. This
can fail when:

- Memory Integrity / HVCI blocks the bootstrap driver.
- The Microsoft vulnerable driver blocklist rejects it.
- Endpoint protection quarantines or blocks the service.
- The process is not elevated.
- A stale service or mapped image is still present.

Reboot, confirm elevation, and check the endpoint protection history. The mapper
prints a neutral status line; it does not write a log file.

## The menu is blank or does not open

Install the Microsoft Edge WebView2 Runtime. The loader DLL is shipped beside
the executable, but the runtime itself is a separate Microsoft component.

If the page loads but stays black, close the overlay and remove the browser
profile cache under `%LOCALAPPDATA%\RobRun\WebView2`. The next start recreates it.

## Hotkeys do not work

- Some applications reserve `F1`, `Insert`, or `End`. Try the `Ctrl` variants.
- Run the overlay at the same integrity level as the game. A non-elevated
  foreground process can prevent a low-level hook from receiving keys.
- If the game runs as Administrator and the overlay does not, Windows blocks
  input between integrity levels.
- Close other overlay or macro tools that install keyboard hooks.

## The overlay is invisible in fullscreen

RobRun uses a layered, topmost, click-through window with DirectComposition.
Exclusive fullscreen can bypass desktop composition. Use borderless windowed or
windowed mode.

## ESP draws but chams or vehicles do not

Chams depend on mesh data and pose reads from the current game build. A game
update can invalidate bone, prefab, or vehicle offsets while leaving basic ESP
working. Regenerate the offset headers and review `docs/OFFSETS.md`.

Vehicle markers also require the relevant menu toggles and a readable vehicle
list. Remote names and health appear only when the game replicates them.

## Settings do not persist

The default path is `%APPDATA%\RobRun\RobRun.ini`. If the directory is not
writable, the overlay falls back to a file beside the executable. Check both
locations. A portable `RobRun.ini` beside the executable takes precedence over
the AppData copy.

To reset, close the overlay and delete the active `RobRun.ini`. Defaults are
recreated on the next start.

## The overlay exits immediately

Another instance may already be running. RobRun uses a local single-instance
mutex. Check Task Manager for an existing `RobRun.exe`.

If it exits after the graphics initialization message, update the graphics
driver and confirm Direct3D 11 and DirectComposition are available. Remote
desktop sessions and some virtual machines do not expose a compatible surface.

## Build failures

See the troubleshooting table in [BUILD.md](../BUILD.md). Build output belongs in
`build/`; the release package is assembled in `dist/`. Do not copy individual
objects or stale binaries into the release directory.
