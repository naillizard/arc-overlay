# Arc Raiders Overlay (Go)

A cross-platform game overlay that displays https://metaforge.app/arc-raiders
in a borderless, transparent, always-on-top Chrome window.
Distributed as a **single binary** — no runtime, no pip, no install.

-----

## Features

- **Single binary** per platform — just download and run
- **Global hotkeys** — toggle show/hide and click-through from anywhere
- **System tray** — opacity presets (30/50/70/85/100%), show/hide, quit
- **Three ways to set opacity** — config file, CLI flag, or tray menu
- **Click-through mode** — game keeps mouse/keyboard focus
- **Cross-platform** — Linux (X11/XWayland), Windows, macOS

-----

## Quick Start

### Linux (CachyOS / Arch)

```bash
# System deps (only needed at runtime on Linux)
sudo pacman -S xdotool wmctrl xorg-xprop

# Run
./arc-overlay-linux-amd64
```

### Windows

```
arc-overlay-windows-amd64.exe
```

No dependencies. Windows 10+ only (uses layered windows API).

### macOS

```bash
./arc-overlay-darwin-amd64
# Grant Accessibility permission when prompted (needed for opacity + hotkeys)
```

-----

## Hotkeys

|Shortcut        |Action                            |
|----------------|----------------------------------|
|`Ctrl+Shift+F12`|Toggle show / hide overlay        |
|`Ctrl+Shift+F11`|Toggle click-through ↔ interactive|

Change in `~/.config/arc-overlay/config.ini`.

-----

## Configuration

**Config file location:**

- Linux: `~/.config/arc-overlay/config.ini`
- Windows: `%APPDATA%\arc-overlay\config.ini`
- macOS: `~/Library/Application Support/arc-overlay/config.ini`

```ini
[overlay]
url                  = https://metaforge.app/arc-raiders
opacity              = 0.85
hotkey_toggle        = ctrl+shift+f12
hotkey_clickthrough  = ctrl+shift+f11
window_title         = Arc Raiders Overlay
start_visible        = true
```

### Three ways to set opacity

|Method         |Example                        |
|---------------|-------------------------------|
|**Config file**|`opacity = 0.70`               |
|**CLI flag**   |`./arc-overlay --opacity 0.70` |
|**Tray menu**  |Right-click tray icon → Opacity|

Changes made via the tray are written back to the config file automatically.

-----

## CLI Flags

```
./arc-overlay [flags]

Flags:
  -o, --opacity float     Overlay opacity 0.05–1.0
      --url string        Override target URL
      --hotkey string     Override toggle hotkey (e.g. ctrl+shift+f12)
      --hidden            Start with overlay hidden
      --generate-config   Write default config.ini and exit
```

-----

## Building from Source

### Prerequisites

- Go 1.22+
- Linux build deps: `sudo pacman -S libx11 libxtst`
- Windows cross-compile: `sudo pacman -S mingw-w64-gcc`

```bash
git clone https://github.com/yourusername/arc-overlay
cd arc-overlay
go mod tidy

# Build for current platform
go build -o arc-overlay .

# Or use Make
make linux      # builds dist/arc-overlay-linux-amd64
make windows    # cross-compiles from Linux (requires mingw-w64)
make darwin     # must run on macOS
make all        # all three
```

-----

## Platform Notes

### Linux — Wayland / Hyprland

The overlay launches Chrome under XWayland, so `xdotool`/`xprop`/`wmctrl` work normally.

For native Wayland compositors, you can also pin opacity via window rules:

```ini
# ~/.config/hypr/hyprland.conf
windowrulev2 = opacity 0.85 0.85, title:^(Arc Raiders Overlay)$
windowrulev2 = pin, title:^(Arc Raiders Overlay)$
```

To wire the Hyprland toggle to the binary:

```ini
bind = SUPER, F12, exec, pkill arc-overlay || /path/to/arc-overlay
```

### Windows

Uses `SetLayeredWindowAttributes` for opacity and `WS_EX_TRANSPARENT` for click-through.
Works on Windows 10 and 11. No admin rights required.

### macOS

Opacity control uses `System Events` via AppleScript and requires
**System Preferences → Privacy & Security → Accessibility** permission.
Global hotkeys also require Accessibility permission.

-----

## Anti-Cheat

This tool does **not**:

- Read game memory
- Hook rendering APIs
- Inject code into any process

It only launches a Chrome window and manages it through standard OS window manager APIs.
Compatible with Easy Anti-Cheat.
