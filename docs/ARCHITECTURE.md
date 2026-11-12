# Architecture

RobRun has three cooperating binaries. The overlay never injects a DLL into the
game; all game access goes through a kernel transport that is mapped at runtime.

```text
RobRunMapper.exe
  -> loads a signed vulnerable Intel driver (bootstrap)
  -> maps RobRun.sys into kernel memory
  -> unloads the bootstrap driver

RobRun.sys
  -> creates \Device\RobRun and \??\RobRun
  -> publishes a boot-scoped request key under HKLM\SYSTEM\RobRun

RobRun.exe
  -> opens \\.\RobRun
  -> reads the key and exchanges IOCTLs
  -> samples the game, renders the overlay, hosts the settings page
```

## Overlay

`src/overlay/rr_esp.c` is the process entry point and owns the window, input,
and lifetime of the worker threads.

| Thread | Responsibility |
|---|---|
| Window thread | Message loop, overlay window, hotkeys, menu visibility, shutdown |
| Reader thread | Calls `game_snapshot()`, builds player/vehicle/loot snapshots |
| Render thread | Copies the newest snapshot, runs aim assist, requests repaint |
| LOS workers | Optional line-of-sight capture and geometry checks |
| Menu thread | WebView2 window and settings bridge |

The reader and render threads exchange double-buffered snapshots under
`g_cs`. The window thread copies the current render snapshot before painting.
A single-instance mutex prevents two overlays from sharing the same input and
configuration.

`rr_game.c` performs world, camera, character, vehicle, loot, and marker
discovery. Discovery is deliberately conservative: candidates are validated by
class name, object header, and field reads before use. Heap regions are found
through the driver's region query and cached for the session, with periodic
rescans after scene changes.

`rr_mem.c` is the only overlay component that talks to the driver. It opens the
device, loads the request key from the registry, and exposes bounded read,
write, batch-read, image-base, PEB, and region queries. Every request is limited
by `RR_MAX_TRANSFER` and `RR_BATCH_MAX` from `src/shared/rr_abi.h`.

`rr_draw.c`, `rr_aim.c`, and `rr_los*.c` consume snapshots and never read game
memory directly, except for the small camera refresh performed immediately
before painting.

## Kernel transport

`src/driver/robrun_drv.c` is a single translation unit. `DriverEntry` starts a
system thread so object creation and registry writes happen at PASSIVE_LEVEL in
a normal kernel context. The thread creates a uniquely named device, deletes any
stale DOS symlink, and publishes `RingToken` for the current boot.

Requests use `METHOD_BUFFERED` and the shared `RR_CMD` / `RR_BATCH` layout from
`src/shared/rr_abi.h`:

| IOCTL | Purpose |
|---|---|
| `RR_IO_READ` | Copy target memory into the system buffer |
| `RR_IO_WRITE` | Copy system-buffer data into target memory |
| `RR_IO_BASE` | Read the target PEB image base |
| `RR_IO_PEB` | Return the target PEB address |
| `RR_IO_REGION` | Return one `MEMORY_BASIC_INFORMATION` descriptor |
| `RR_IO_BATCH` | Perform up to 64 reads in one call |
| `RR_IO_DETACH` | Delete the DOS symlink |

Each request carries the boot-scoped key. The driver snapshots request fields
before any copy because `METHOD_BUFFERED` reuses the system buffer for the reply.
Batch replies clear the output buffer first, then place item status bytes after
the data region.

`RR_IO_DETACH` removes only the symbolic link. The mapped image remains resident
until Windows restarts.

## Mapper

`src/mapper/kdmapper` is a trimmed kdmapper tree. `kernel_mapper.cxx`:

1. Loads the embedded signed Intel driver through the service path.
2. Reads the payload (default `RobRun.sys` beside the mapper).
3. Maps the payload with `mapper::map_driver`.
4. Unloads the bootstrap driver.

The mapper is x64-only and accepts one optional argument, the payload path. It
does not wait for interactive input and does not use the old channel protocol.

## Settings and menu

`menu_bridge.h` defines `BR_Config`, the default/minimum/maximum schema, and the
bridge API. `rr_config.c` implements defaults, validation, atomic load/save, the
`%APPDATA%\RobRun\RobRun.ini` location, and the portable override beside the
executable. `menu_webview.cpp` hosts the embedded page in a dedicated window
thread and translates string messages into config changes.

The menu runs with DevTools, default context menus, status bar, zoom, and browser
accelerator keys disabled. Navigation is restricted to the embedded resource.
