# RetroTerm (v4.1.0)

<div align="center">
  <img src="assets/Presentation_image.png" alt="RetroTerm Presentation" width="800">
</div>

## Latest Changes (v4.1.0)

- **Per-Connection SFTP Mount Point History**: SFTP drive/mount preferences (Mount 1 & Mount 2 drive letters on Windows, mount folder paths on macOS/Linux, remote root paths, and read-only flags) are now stored **per connection** (`user@host:port`, up to 64 servers in MRU order in `sftp_mounts.ini`) instead of globally, across **Windows**, **macOS**, and **Linux** (for both saved profiles and Quick Connect sessions).

## Latest Changes (v4.0.0)

- **Connection → Reconnect Menu Action**: Added a `Reconnect` item right before `Disconnect` in the `Connection` menu across **macOS**, **Windows**, and **Linux** to quickly reconnect or restart the active/previous session (with active SFTP session/mount guards and credential handling).
- **High-Throughput SFTP Drive Transfers**: Added a 1 MB sliding read-ahead cache (`512 KB` retained tail with read-forward to avoid `libssh2_sftp_seek64` pipeline flushes on out-of-order Windows `CopyFile2` reads), 512 KB sequential write-behind coalescing, 2 MB TCP socket buffers (`SO_RCVBUF`/`SO_SNDBUF`), and hardware AES-GCM cipher preference in `rt_sftp_vfs.c` for steady full-speed large-file transfers on mounted SFTP drives.
- **Default Profile at Startup Restored**: When a configured profile has **Default profile at startup** enabled (`is_default`), RetroTerm now skips the WarGames startup intro and connects directly to that profile on launch across **macOS**, **Windows**, and **Linux**.

## Latest Changes (v3.8.1)

- **Windows SFTP Drive File Overwrite Fix**: Fixed copying files onto existing files on mounted WinFsp SFTP drives (`rt_sftp_vfs.c`, `rt_win_sftp_drive.c`). `rt_sftp_vfs_open` now immediately returns `RT_VFS_ERR_EXISTS` (`STATUS_OBJECT_NAME_COLLISION`) for existing regular files opened with `CREAT | EXCL` so Windows Explorer displays the standard **Replace or Skip Files** prompt instead of a file system error; `fs_overwrite` and `fs_set_file_size` fall back to `O_TRUNC` reopen when `fsetstat` truncation is unsupported, `fs_open` no longer silently downgrades write requests to read-only, and `fs_set_delete` is implemented for `SupportsPosixUnlinkRename`.

## Latest Changes (v3.8.0)

- **Matrix Screensaver CPU & GPU Optimization**:
  - Precomputed glyph (`core` + `halo`) lookup tables and cached static backgrounds/vignettes for the Standard Matrix renderer, eliminating repeated per-pixel bilinear sampling.
  - Replaced multi-tap Gaussian convolutions in the CRT Matrix renderer with an `O(1)` 2-pass sliding-window box blur, half-resolution glow combining, precomputed bilinear indices, and fast background-pixel skipping (~60% lower per-frame cost).
  - Added 30 FPS frame pacing (`rt_screensaver_render_paced`), software render resolution capping (`≤ 1280×800` with GPU linear upscaling in Modern/HiDPI mode), GPU texture upload skipping on unchanged frames, and minimized-window render skipping on Windows.
- **System Proxy Support for Check for Updates**: Enabled Windows system/PAC/WPAD proxy detection (`WINHTTP_ACCESS_TYPE_AUTOMATIC_PROXY` with IE/PAC fallback and NTLM/Negotiate auto-logon) in the GitHub update checker (`rt_update.c`).

## Latest Changes (v3.7.0)

- **GitHub Check for Updates System**: Automatic non-blocking startup check and manual `Check for Updates...` menu action (`Help` menu on all platforms and app menu on macOS) querying GitHub releases (`TheSynthMaster/RetroTerm`) across **macOS**, **Windows**, and **Linux**. When a newer version is available, a themed update window displays the new version number, download link, and scrollable release notes with **Open Page**, **Remind Me Next Time**, and **Skip This Version** buttons (user choice persisted in `settings.ini`).

## Latest Changes (v3.6.0)

- **Calibrated PLATO Real Plasma Color**: Refined the optical neon-orange phosphor color response (`plato_optical.c`) for improved fidelity to classic PLATO gas-plasma displays.
- **Improved WarGames Copy/Paste & Selection**: Refined character cell hit-testing, edge snapping, and selection highlight box height/alignment in the WarGames CRT engine so characters are selected cleanly without top-edge clipping.
- **Scrollback-Aware Copy/Paste (Beyond Current Screen)**: Continuous drag text selection across the 2,000-line scrollback buffer with automatic upward/downward scrolling and wheel-scroll support during selection across macOS, Windows, and Linux.
- **Dual Simultaneous SFTP Mounts**: Mount two independent remote SFTP paths at the same time — two drive letters on Windows (WinFsp), or two local mount points on macOS (WebDAV) and Linux (WebDAV + GVFS) — with out-of-`$HOME` default mount paths (`/tmp/RetroTermMounts/Mount1`, `/tmp/RetroTermMounts/Mount2`) and automatic recursive local-mount loop prevention.
- **Active SFTP Mount & Session Exit Guards**: Added confirmation warnings across macOS, Windows, and Linux when closing/quitting RetroTerm with active SFTP mounts or starting a new connection in a window with an active SFTP browser/mount.

## Latest Changes (v3.5.0)

- **CRT Matrix Screensaver**: Dedicated CRT sub-renderer for the Matrix screensaver that follows active CRT display themes (`Real CRT` with or without phosphor override, `WarGames`, `Commodore 64`, `DEC PDP-1`) with discrete phosphor dots, soft scanlines, dual-scale glow/bloom, and a `View → Matrix Screensaver → Renderer` selector (`Follow Theme` / `Always Standard` / `Always CRT`) persisted in `settings.ini`.
- **PLATO Fine Grid Touch (FGT) Fix**: Fixed vertical Y-coordinate viewport scaling on Windows (`rt_win_plato_session.c`) and aligned MicroTutor local-boot touch support on Linux.
- **Exact `1x / 2x / 3x` Window Size Multipliers**: Fixed `View → Window Size` menu sync and exact window snapping (including PLATO `1024×1024` at `2x`) on macOS and Windows, removed the oversized `4x` preset across all platforms, and unified Aspect Fit behavior on manual resize.
- **About Dialog ("Read This")**: Added a `Read This` button with the author's user note across macOS, Windows, and Linux.

## Latest Changes (v3.4.0)

- **2,000-Line Terminal Scrollback Buffer**: Circular UTF-8 scrollback buffer (`libvterm` `sb_pushline` / `sb_popline` / `sb_clear`) preserving cell attributes and 256/TrueColor colors across **macOS**, **Windows**, and **Linux** (automatically isolated from `alt_screen` programs such as `vim`/`less`/`htop` and disabled in native `PLATO` mode).
- **Interactive Themed Scrollbar**: Always visible in **Modern** mode (with dedicated right gutter) and subtly revealed on right-edge hover across all **Optical** and **WarGames** engines, styled with the active display/phosphor theme; supports proportional track clicks, thumb dragging, mouse wheel / precision trackpad scrolling, `Shift+PageUp`/`PageDown`/`Home`/`End`, viewport-aware `Copy All` / text selection, and `Edit → Clear Scrollback`.

## Latest Changes (v3.1.0)

- **PLATO + WarGames Display Mode**: Native 512×512 PLATO bitmap rendering on the WarGames (1983 Electrohome) CRT engine across macOS, Windows, and Linux — borderless square 2048×2048 (`4×4` discrete phosphor dots, dual-scale Electrohome CRT halation, scanline modulation) and peak-preserving 1024×1024 downsample on smaller/1× windows, with linear PLATO touch-panel mapping and full menu/profile integration (`View → WarGames`, Manage Profiles, Quick Connect).
- **Unchanged VT WarGames Engine**: Standard 80×24 text-mode WarGames rendering for SSH, Telnet, and Local PTY remains completely untouched.
- **Cross-Platform PLATO/WarGames Fixes**: Eager/lazy WarGames engine initialization on Windows (including `New Window with Profile`), direct 1:1 D3D11 pixel shader for PLATO+WarGames scanline clarity, direct Win32 `View` submenu radio/enable updates, macOS `validateMenuItem:` enablement in PLATO mode, and PLATO mouse/clipboard guards across macOS, Windows, and Linux.

## Latest Changes (v3.0.0)

- **New WarGames Display Engine (1983 IMSAI 8080 / WOPR)**: Standalone 80×24 optical CRT simulation across macOS, Windows, and Linux featuring a custom character generator, cyan-blue phosphor glow and bloom, subtle scanlines, vignetted blue CRT glass background, phosphor persistence, blinking block cursor, and full profile & menu integration (`View → WarGames`).
- **Interactive WarGames Boot Sequence & Preferred Local Shell**: Launches directly in WarGames mode with the progressive WOPR/David Lightman typewriter intro (`wargames_intro.json`, toggleable via `View → Disable WarGames Intro`) displaying the live `VERSION`-sourced banner, then seamlessly hands off to the OS default local shell (`zsh` on macOS, `PowerShell` on Windows, `bash` on Linux) while preserving the banner on screen.
- **WarGames Monochrome Matrix Screensaver**: Bright WarGames-tinted digital rain rendered over the matching blue vignetted CRT background.
- **New Preset Profile (`StarWars meet Wargames`)**: Built-in Star Wars ASCII telnet profile preconfigured for the WarGames display engine.
- **Windows ConPTY Banner Cursor Sync**: Aligns PowerShell's initial cursor position with the preserved startup banner so typing never jumps the cursor back to row 1.

## Latest Changes (v2.3.0)

- **Windows SFTP Mapped Drive Write-Back Fix**: Fixed local file modification tracking and remote SFTP write-back when opening and editing files from a WinFsp SFTP-mapped drive.
- **Matrix (1999) Digital Rain Screensaver**: Updated the Matrix screensaver with the 53-glyph 1999 repertoire, stationary grid, synchronized cross-dissolve mutations, ~1-in-5 highlighted heads, coordinated cursor stammer, independent deletion strings, and invisible prefixes.
- **Single-Source `VERSION` File**: Centralized version management via `VERSION` (`src/core/rt_version.h` auto-generated by CMake and `build_all.sh`).

## Latest Changes (v2.1.0)

- **Script Shortcuts**: Full quick-execution hotkey support for both standard and PLATO scripts on macOS (including `Ctrl`, `Alt`, `Shift`, `Cmd`, and `F1`–`F12`), plus PLATO key conflict warnings across macOS, Windows, and Linux.

## Latest Changes (v2.0.1)

- **PLATO System Beep Fix**: Wired `plato_terminal_t::beep_callback` to the native OS system alert (`NSBeep()` on macOS, `MessageBeep(MB_OK)` on Windows, matching Linux `rt_linux_audio_beep`) so PLATO `ECHO 0x7B` and MicroTutor beep commands produce audio across all platforms.

## Latest Changes (v2.0)

- **Linux Desktop Edition**: Native SDL2/OpenGL build for Linux `x86_64` and `ARM64` with the same display engines, menus, profiles, scripts, SFTP browser, and PTY support as macOS and Windows, shipped with a simple desktop installer.
- **Native PLATO Sessions**: New `PLATO` protocol in Quick Connect and Manage Profiles for connecting directly to PLATO hosts (e.g. Cyber1), with touch-panel input, PLATO keyboard profiles, PLATO scripts, and a local **MicroTutor** (Z80) runtime for booting `.mte` images.
- **Shell Picker for Local PTY**: Quick Connect and Manage Profiles list the shells actually installed on the current system (e.g. `zsh`/`bash` from `/etc/shells`, or Command Prompt, PowerShell, PowerShell 7, WSL, Git Bash, MSYS2, Cygwin on Windows).
- **Matrix Screensaver**: Optional idle screensaver with the classic digital rain, rendered in the style of the active display engine.
- **Context-Aware Menus**: The **SFTP** menu appears only in SSH sessions and the **Microtutor** menu only in PLATO sessions.
- **Local Terminal Engine (PTY)**: Native local shell sessions via POSIX `openpty` on macOS and Linux and Windows ConPTY alongside SSH and Telnet, selectable directly in Quick Connect and Manage Profiles.
- **Full Modern Terminal Emulation**: VT100/VT220, ANSI/xterm extensions, 256-color and 24-bit TrueColor, alternate screen buffer, mouse reporting (X10/SGR/URXVT), OSC 52 clipboard, full UTF-8/Unicode typography, DECSCUSR cursor styles, and bracketed paste.
- **macOS SFTP Mount (SSHFS Equivalent)**: Mount remote SFTP directories onto a native macOS folder path (`~/RetroTermMount` or custom mount point) via an integrated loopback WebDAV bridge and `mount_webdav`, matching Windows WinFsp SFTP drive mounting.
- **Connection Recovery & 30s Auto-Retry**: Modeless connection-issue dialog across macOS and Windows with clear diagnostics, immediate `Retry Now`, continuous 30-second auto-retry toggle, and clean `Abort`.
- **Profile Startup Scripts**: Per-profile `Startup Script` dropdown in Manage Profiles that executes automatically once the SSH, Telnet, or PTY session is established.
- **macOS Parity & Polish**: Screen text selection highlight with auto-copy HUD toast and right-click paste across all optical and Modern modes, single macOS Keychain vault unlock per session, and auto-connect on **New Window with Profile**.

[![Platform](https://img.shields.io/badge/platform-macOS%2013%2B%20%7C%20Windows%2010%2F11%20%7C%20Linux%20(x86__64%20%26%20ARM64)-orange.svg)](#)
[![Language](https://img.shields.io/badge/language-C11%20%7C%20Cocoa%2FMetal%20%7C%20Win32%2FDirect3D%2011%20%7C%20SDL2%2FOpenGL-blue.svg)](#)
[![Protocols](https://img.shields.io/badge/protocols-SSH2%20%7C%20Telnet%20%7C%20Local%20PTY%20%7C%20PLATO%20%7C%20SFTP-brightgreen.svg)](#)
[![Display](https://img.shields.io/badge/display-PlatoLives%20Optical%20%2B%20Modern%20Vector%20Grid-purple.svg)](#)

<div align="center">
  <img src="assets/retroterm_icon.png" alt="RetroTerm Icon" width="160">
</div>

**RetroTerm** is a native cross-platform terminal emulator for macOS, Windows, and Linux, combining a modern VT100/VT220/xterm parser (`libvterm`), SSH2 (`libssh2`), Telnet, Local PTY, native PLATO sessions, and SFTP file management with the physical vintage optical display simulations of **PlatoLives**.

Instead of rendering only flat pixels in a generic window, RetroTerm lets you work inside authentic optical hardware models—an **orange gas-plasma panel**, a **shadow-mask color CRT**, a **Tektronix 4014 Direct View Bistable Storage Tube (DVBST)**, a **DEC PDP-1 Type 30 precision CRT**, a **Commodore 64 (VIC-II)**, or the **WarGames (1983 WOPR/IMSAI CRT)**—while preserving the speed, ergonomics, and capabilities of a modern workstation terminal, including a dedicated **Modern Dynamic Grid** mode for crisp high-DPI Unicode coding sessions.

---

# What's new in v2.0

### Linux Desktop Edition
RetroTerm now runs natively on Linux (`x86_64` and `ARM64`) through SDL2 and OpenGL, sharing the same C11 core as the macOS and Windows apps:
- All 8 display engines, SSH / Telnet / PTY / PLATO sessions, profiles, keymaps, scripts, reconnect dialog, and Performance HUD.
- Built-in menu bar that can be auto-hidden (**View → Hide Menu Bar**) and revealed by moving the mouse to the top edge.
- SFTP browser plus **Map Remote Path as Linux Folder**, exposed through the local WebDAV bridge and mounted via GVFS (`gio mount`) when available.
- Desktop installer (`install.sh`) that copies the right binary for your architecture to `~/.local/bin/retroterm` and registers an application launcher.

### Native PLATO Sessions & MicroTutor
`PLATO` is now a first-class protocol next to SSH, Telnet, and PTY, using the PlatoLives terminal core with its native 512×512 display:
- Connect to PLATO hosts from Quick Connect or a profile (a **Cyber1.org** preset is included).
- Mouse clicks act as touch-panel input; PLATO-specific **keyboard profiles**, double-tap Access/Shift letters, selectable arrow-key modes (Standard / WASD / WASX / WADX), and a PLATO keyboard reference.
- Dedicated PLATO script manager and scripting reference.
- **Microtutor** menu: load and boot a local MicroTutor executable (`.mte`) on the built-in Z80 runtime, with an optional Z80 diagnostic log.

### Local Terminal (PTY) Alongside SSH & Telnet
RetroTerm now embeds a third first-class transport engine alongside SSH and Telnet: **Local Terminal (PTY)**.
- **macOS & Linux**: POSIX `openpty` spawning your login shell (`$SHELL`, e.g. `zsh`) with full `TERMIOS`, UTF-8 `LC_CTYPE`, and dynamic `TIOCSWINSZ` resize.
- **Windows**: Native Windows **ConPTY** (`CreatePseudoConsole`) spawning PowerShell, Command Prompt, or a custom shell executable.
- **Shell picker**: Quick Connect and the profile editor offer a dropdown of shells detected on the running system — entries from `/etc/shells` on macOS/Linux; Command Prompt, Windows PowerShell, PowerShell 7, WSL, Git Bash, MSYS2, and Cygwin on Windows when installed — plus a **Default** entry and a custom path.
- Full support in **Quick Connect**, **Manage Profiles**, **Connect with Profile**, and **New Window with Profile**.

### Modern Mode xterm & VT220 Completeness
In `Modern Dynamic Grid` (and throughout `libvterm` integration), RetroTerm supports:
- VT100 / VT220 and ANSI escape sequences, scroll regions (`DECSTBM`), and cursor addressing.
- **256-color** and **24-bit TrueColor** (`SGR 38;2;r;g;b` / `48;2;r;g;b`).
- **Alternate Screen Buffer** (`?1049h` / `?1049l`) for full-screen TUIs (`vim`, `htop`, `tmux`, `less`, `mc`).
- **Mouse Reporting** (`?1000`, `?1002`, `?1003`, `?1006` SGR) and mouse wheel scrolling.
- **OSC 52 Clipboard** integration, **OSC 0/2** dynamic window titles, **DECSCUSR** cursor shape/blink, **Focus Events** (`?1004`), and **Bracketed Paste** (`?2004`).
- Full **UTF-8 / Unicode** CoreText/DirectWrite rasterization with crisp vector Powerline and box-drawing glyphs.

### SFTP Browser & Remote Drive Mount (Windows + macOS)
- **Integrated SFTP File Browser** over active SSH sessions (upload, download, directory navigation, rename, mkdir, delete, permissions/details).
- **Windows SFTP Drive Mount**: Mount any SFTP path to a native Windows drive letter (`D:`–`Z:`) via WinFsp (`rt_sftp_vfs`).
- **macOS SFTP Mount Point**: Mount any SFTP path to a local macOS directory (`~/RetroTermMount` or custom folder) through RetroTerm's loopback RFC 4918 WebDAV bridge and native `/sbin/mount_webdav`, with Finder integration and clean unmount on disconnect.

### Non-Blocking Connection Diagnostics & 30s Auto-Retry
Inspired by PlatoLives' resilient connection architecture, network failures and unexpected drops display a theme-synchronized, non-blocking recovery window:
- **Clear Failure Classification**: Distinguishes DNS resolution errors, refused connections (server down/port closed), timeouts, unreachable hosts, authentication errors, host-key verification issues, and unexpected mid-session drops.
- **Retry Now**: Immediately re-attempts connection while preserving existing terminal scrollback/context.
- **Continuous 30s Auto-Retry**: Toggleable countdown timer that continuously retries every 30 seconds until connected or aborted.
- **Abort**: Cancels active retry timers and sockets cleanly, wipes temporary in-memory retry credentials, and returns offline.

### Profile Startup Scripts & Instant Profile Windows
- **Startup Script Selection**: Manage Profiles includes a **Startup Script** dropdown listing all saved automation scripts. When a profile is launched, its assigned script starts automatically as soon as the SSH, Telnet, or PTY session enters the connected state.
- **New Window with Profile (macOS & Windows)**: Opens a dedicated terminal window styled for that profile and initiates its saved connection immediately.
- **Preset Profiles**: The profile list includes ready-to-use presets (added if missing) — `Localhost (PTY)` in Modern mode, `Star Wars ASCII (Blinkenlights)` on Tektronix, `Telehack` on Real Plasma, and `Cyber1.org` over PLATO.

### Matrix Screensaver
**View → Matrix Screensaver** starts the classic falling-glyph digital rain on demand or after a period of inactivity (Disabled, 1, 2, 5, or 10 minutes; default 2 minutes, saved in settings). The rain follows the active display engine — green with write flare on Tektronix, orange plasma glow on PLATO modes, P7 radar phosphor on PDP-1, VIC-II blues on C64, film-accurate green in Modern, and random colors on the color CRT modes — and honors any active phosphor color override. Any key press, click, or mouse movement dismisses it without sending that input to the session.

---

# Display Engines

RetroTerm provides **9 selectable display modes** tailored for both vintage hardware fidelity and modern day-to-day terminal work:

1. **Real Plasma**: Gas-plasma panel simulation with configurable persistence decay (100 ms – 5000 ms), spatial distortion, and selectable phosphor overrides (Orange, P31 Green, P40 Amber, P4 White).
2. **Crisp Monochrome**: High-contrast sharp monochrome matrix emulation with instant response and zero geometric distortion.
3. **Crisp Color**: Sharp multi-color matrix display supporting ANSI/xterm palettes.
4. **Real Color CRT**: RGB phosphor CRT pipeline featuring adjustable beam profile, phosphor decay, scanlines, and tube curvature distortion.
5. **Real Tektronix 4014 (DVBST)**: Direct-view bistable storage tube simulation with selectable baud pacing, green-tint P31 phosphor glow, erase-flash physics, and accurate background noise toggle.
6. **DEC PDP-1 Type 30 (1964)**: Precision point-plotting CRT with P7 cascade phosphor simulation (cyan prompt flash shifting into golden-amber persistence), 1961 MIT Codeword / 1964 Type 33 fonts, and configurable refresh rate (5–60 Hz).
7. **Commodore 64 (VIC-II)**: Authentic 8-bit display with RF composite, Commodore 1702 CRT, and Crisp Hires presets, selectable 12.5% border modes (including Turbo Loader Border FX), and Classic Blue / Multi-Color / Amber / Green palettes.
8. **Modern Dynamic Vector Grid**: Resizable variable-column/row grid paired with Apple Metal (macOS), Direct3D 11 (Windows), or OpenGL (Linux) GPU text rendering, configurable monospace font family/size, cursor styles (Block, Underline, Bar), and full TrueColor / UTF-8 support. Not available in PLATO sessions.
9. **WarGames (1983 IMSAI 8080 / WOPR)**: Standalone 80×24 optical CRT simulation for SSH, Telnet, and Local PTY (custom character generator, cyan-blue phosphor glow and bloom, subtle scanlines, vignetted blue CRT glass background, phosphor persistence, blinking block cursor, and interactive WOPR/David Lightman startup sequence), plus borderless square 512×512 native PLATO bitmap rendering (`2048×2048` / `1024×1024`).

---

# Protocols, Security & Ergonomics

| Capability | Details |
| :--- | :--- |
| **SSH2 Transport** | `libssh2` with non-blocking sockets, OpenSSH host-key (`known_hosts`) verification prompt, password and private-key auth, dynamic window resize (`PTY` window-change) |
| **Telnet Transport** | Asynchronous RFC 854 / 855 / 1073 (`NAWS`) / 1091 (`TTYPE`) client with clean disconnect/reconnect tracking |
| **PLATO Transport** | Native PlatoLives terminal session over TCP with touch-panel input, PLATO keymaps, scripts, and local MicroTutor (Z80) execution |
| **Local PTY** | POSIX `openpty` on macOS and Linux, Windows `ConPTY` on Windows 10/11, with a per-profile shell picker |
| **Credential Vault** | Encrypted storage via **macOS Keychain** (`rt_mac_keychain`) and **Windows Credential Manager**, plus `rt_ssh_secure_zero()` memory wiping. On Linux, saved passwords are kept obfuscated (not encrypted) in `~/.retroterm/credentials.ini` |
| **Direct Copy & Paste** | Drag mouse anywhere on the screen (both Vintage Optical and Modern modes) to highlight and auto-copy with an on-screen HUD toast; right-click to paste directly |
| **Custom Keymaps & Scripts** | Multi-profile keyboard remapping (`Cmd+K` / `Ctrl+K` reference) and state-aware automation scripts (`wait_text`, `send`, `wait`, variables, loops) |

---

# Menus and Navigation

Consistent menu structure across macOS, Windows, and Linux:

- **Connection**: Quick Connect, Connect Default, Connect with Profile, Manage Profiles, New Window, New Window with Profile, Disconnect, Close Window, Quit
- **SFTP** (SSH sessions only): SFTP File Browser, Map SFTP Path as Mount Point / Drive / Linux Folder, Unmount SFTP Path / Drive
- **Microtutor** (PLATO sessions only): Load and Boot from MTE, Z80 Diagnostic Log
- **Scripts**: Run saved scripts, Manage Scripts, Scripting Reference (PLATO scripts in PLATO sessions)
- **Keyboard**: Select Keyboard Layout, Manage Keyboard Profiles, Keyboard Reference (PLATO keyboard profiles, double-tap, and arrow modes in PLATO sessions)
- **View**: All 9 Display Engines (including **WarGames**), per-engine hardware options (Plasma/CRT/Tektronix/PDP-1/C64/Modern Font & Cursor), Window Size presets (1×–4× / Aspect Fit), Full Screen (`F11`), Performance HUD (`F12`), Matrix Screensaver, Disable WarGames Intro, Override Phosphor Color, Hide Menu Bar (Linux)
- **Edit**: Copy Selection, Copy Screen Text, Paste, Live Text Buffer, Cancel Paste, Send Control Signals / Function Keys / Editing Keys
- **Tools**: Diagnostic Log, Renderer Performance Log
- **Help**: Keyboard Reference, Scripting Reference, About RetroTerm

---

# Supported Systems

| Platform | Interface | GPU / System Backend |
| :--- | :--- | :--- |
| **macOS 13+ (Apple Silicon & Intel)** | Native Cocoa App (`RetroTerm.app`) | Apple Metal 60 FPS, CoreText, Keychain, `openpty`, WebDAV (`mount_webdav`) |
| **Windows 10/11 (x86_64)** | Native Win32 Desktop | Direct3D 11, DirectWrite, WinCNG/Credential Manager, ConPTY, WinFsp |
| **Windows 10/11 (ARM64)** | Native Win32 Desktop (AArch64) | Direct3D 11, DirectWrite, WinCNG/Credential Manager, ConPTY, WinFsp |
| **Linux (x86_64 & ARM64)** | SDL2 Desktop App | OpenGL, SDL2, OpenSSL (`libcrypto.so.3`), `openpty`, GVFS (`gio`) for SFTP folder mounts |

---

# Building

RetroTerm builds natively on macOS with CMake and cross-compiles Windows and Linux `x86_64` / `ARM64` binaries using `zig cc`.

### Build All Platforms (Windows, Linux & macOS)

Requirements on macOS: Xcode Command Line Tools, CMake, `libssh2`, and `zig`. The Linux targets additionally need SDL2 and OpenSSL headers (e.g. from Homebrew); if they are missing, the Linux step is skipped.

```bash
./build_all.sh
```

Build outputs and verification:
- `build/RetroTerm-windows-x86_64.exe`
- `build/RetroTerm-windows-arm64.exe`
- `build/RetroTerm-linux-x86_64`
- `build/RetroTerm-linux-arm64`
- `build/RetroTerm-linux-desktop-install.tar.gz`
- `build-mac/RetroTerm.app`
- Runs the full `ctest` suite automatically against all core and transport modules.

### Installing on Linux

```bash
tar -xzf RetroTerm-linux-desktop-install.tar.gz
./linux_desktop_install/install.sh
```

The Linux binaries require SDL2, OpenGL, and OpenSSL 3 runtime libraries.

### Native macOS CMake Build & Test Only

```bash
cmake -S . -B build-mac
cmake --build build-mac -j
ctest --test-dir build-mac --output-on-failure
```

---

# Technical Details

| Component | Details |
| :--- | :--- |
| **Core Architecture** | Portable C11 core shared identically across macOS, Windows, and Linux UIs |
| **VT Engine** | `libvterm` (VT100 / VT220 / xterm-256color / TrueColor / OSC / Mouse / AltScreen) |
| **Optical Pipeline** | `PlatoLives` C11 renderers (`Real Plasma`, `CRT`, `Tektronix 4014`, `PDP-1 Type 30`, `C64 VIC-II`) + standalone `WarGames` CRT engine (`rt_wargames`) |
| **Modern Renderer** | GPU-accelerated texture atlas (`rt_modern` + CoreText / DirectWrite glyph rasterization) |
| **SSH & SFTP** | Asynchronous non-blocking `libssh2` + virtual filesystem layer (`rt_sftp_vfs`) |
| **macOS Drive Bridge** | Multi-threaded loopback RFC 4918 WebDAV server (`rt_webdav_sftp`) + `/sbin/mount_webdav` |
| **Connection Diagnostics** | Shared state classifier (`rt_conn_diag`) + modeless Cocoa / Win32 auto-retry dialogs |
| **Test Suite** | 17 automated CTest suites (`smoke`, `vt`, `adapter`, `all_engines`, `ssh`, `sftp_vfs`, `script`, `keymap`, `telnet`, `pty`, `settings`, `modern`, `conn_diag`, `wargames`, `wargames_integration`, `plato_core`, `screensaver`) |
