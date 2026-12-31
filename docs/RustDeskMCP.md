# RustDeskMCP

RustDeskMCP is a modified RustDesk fork that embeds a local MCP server into the desktop Flutter client so an AI agent can drive RustDesk through explicit MCP tools instead of only through direct human GUI interaction.

## Upstream basis

- Upstream project: [RustDesk 1.5.5](https://github.com/rustdesk/rustdesk/tree/1.5.5)
- MCP implementation: [YaoxinCS/RustdeskMCP](https://github.com/YaoxinCS/RustdeskMCP)
- Upstream license: AGPL-3.0
- Fork notice and attribution: [../NOTICE.md](../NOTICE.md)

This repository intentionally preserves the upstream RustDesk codebase and layers MCP behavior on top of it instead of replacing the normal product flow.

## Design goals

- Preserve the normal non-MCP RustDesk user path.
- Expose MCP only when the user enables it from `Settings -> Security -> Enable MCP server`.
- Keep this fork separate from a normal RustDesk installation by using the `RustDeskMCP` app identity.
- Make MCP actions follow the same user-visible connection path as RustDesk sessions.
- Support remote vision-driven operation by exposing actual remote desktop frames.

## Current MCP scope

### Desktop session

Implemented desktop MCP tools:

- `open_desktop_session`
- `input_password`
- `select_desktop_display`
- `get_desktop_frame`
- `lock_remote_user_input`
- `unlock_remote_user_input`
- `mouse_move`
- `mouse_click`
- `keyboard_input`
- `keyboard_hotkey`

Current desktop behavior:

- desktop sessions open through the normal RustDesk connection path
- multi-display selection is explicit
- frame capture returns a remote desktop frame for the selected display
- local human input through `RustDeskMCP` can be explicitly dropped while MCP actions continue through a bypass path

### Terminal session

Implemented terminal MCP tools:

- `open_terminal_session`
- `input_password`
- `terminal_input`
- `terminal_output`

Current terminal behavior:

- terminal sessions open through the normal RustDesk terminal path
- terminal output is cached and can be read back through MCP
- a command ending with `\n` is internally submitted by `terminal_input`
- `terminal_output.output` is ANSI-stripped and `terminal_output.rawOutput` preserves the raw decoded stream

### Not implemented yet

This fork does not yet expose MCP support for:

- camera sessions
- printer flows
- other RustDesk session types outside desktop and terminal

## Runtime model

### App identity

On macOS, Windows, and Linux, this fork uses the `RustDeskMCP` app identity and separate application data and service names.

### MCP enablement

The supported enablement path is the GUI setting:

- `Settings -> Security -> Enable MCP server`

This fork does not rely on a dedicated `--mcp` startup mode for normal usage.

### Local endpoint

The built-in server listens on:

- `http://127.0.0.1:59940/mcp`

The transport is JSON-RPC 2.0 over HTTP `POST`. Requests carrying an `Origin` header are rejected, so web pages cannot invoke the local bridge. Use a native MCP client.

## Recommended workflow

### Desktop workflow

1. Call `open_desktop_session(id)`.
2. If `needsPassword` is true, call `input_password(session, password)`.
3. If the peer has multiple displays, inspect `displays` and call `select_desktop_display`.
4. Call `get_desktop_frame` before acting.
5. For a multi-step automation task, call `lock_remote_user_input` once at the start.
6. Send mouse and keyboard operations.
7. Fetch another desktop frame after meaningful UI changes.
8. Call `unlock_remote_user_input` when the task finishes.

### Terminal workflow

1. Call `open_terminal_session(id, rows?, cols?)`.
2. If `needsPassword` is true, call `input_password(session, password)`.
3. Send a command through `terminal_input(session, terminalId, "<command>\n")`.
4. Poll `terminal_output`.
5. Prefer explicit output markers when the command must be machine-read.

## Important caveats

- `session` is the MCP-facing handle. `actualSession` is diagnostic and should not be treated as the public handle.
- `input_password` may still report `connected: false` for terminal sessions even when the password path was accepted. Terminal readiness should be verified by sending input and reading output.
- `get_desktop_frame` is the authoritative source for remote vision automation. A screenshot of the local host desktop is not an acceptable substitute.
- The input lock is local to the `RustDeskMCP` client and drops human input sent through that client. It is not the old remote-side `block-input` behavior.

## Related repo assets

- Agent-oriented skill: [../skills/rustdesk-mcp-operator/SKILL.md](../skills/rustdesk-mcp-operator/SKILL.md)
- More detailed MCP workflow notes: [../skills/rustdesk-mcp-operator/references/mcp-workflows.md](../skills/rustdesk-mcp-operator/references/mcp-workflows.md)

## macOS Apple Silicon

The manual **Build RustDeskMCP** Actions workflow accepts `all`, `macos-arm64`, `windows-x64`, or `linux-x64`. The macOS job defaults to the `macos-26` runner and also offers `macos-15`. It uses Rust 1.81, Flutter 3.44.9, the matching Flutter bridge, and `arm64-osx` vcpkg dependencies. Before creating `RustDeskMCP-1.5.5-aarch64.dmg` and its SHA-256 file, it ad-hoc re-signs the app with `.github/scripts/sign-macos-app.sh` and verifies its `--version` output. The build targets macOS 12.3 or newer and needs no Apple signing secrets.

Copy `RustDeskMCP.app` to `/Applications` alongside the official app. On first launch, clear quarantine with `xattr -cr /Applications/RustDeskMCP.app` or allow the app in System Settings → Privacy & Security. Its executable is `RustDeskMCP`, bundle ID is `com.carriez.rustdeskmcp`, and URL scheme is `rustdeskmcp://`. Its normal configuration and IPC paths use the RustDeskMCP app name. The local MCP endpoint is shared by all copies of this fork, so only one can bind port 59940.

Start the app, enable **Settings → Security → Enable MCP server**, then connect an MCP client to `http://127.0.0.1:59940/mcp`. The macOS build uses `--hwcodec --screencapturekit` without `--vram`: decoded frames reach the RGBA capture hook. GPU-only texture capture is not supported by the bridge. Mouse coordinates, keyboard layout and modifier behavior depend on the remote desktop; terminal decoding uses a per-chunk UTF-8/GBK heuristic, so split multibyte characters or other encodings may be corrupted.

CI compilation and actual execution on Apple Silicon, coexistence, permissions, session forwarding, frame capture, and interoperability with Windows and macOS peers must be verified using the resulting DMG. The ad-hoc signed app is not Developer ID notarized.

## Windows x64

The `windows-x64` job uses Windows 2022, Rust 1.75, Flutter 3.24.5, the default Flutter bridge, and `x64-windows-static` vcpkg dependencies. It builds with `--hwcodec` and without `--vram`, and produces `RustDeskMCP-windows-x64-1.5.5.zip` with a SHA-256 file. Extract the archive into its own directory and start `RustDeskMCP.exe`. The portable package does not require signing secrets.

When a Windows client controls macOS and **Swap control-command key** is off, Alt and Win are exchanged for the remote Mac, including keyboard and mouse modifiers. MCP keyboard and mouse input bypasses both this mapping and the built-in swap. A macOS client controlling Windows keeps the upstream behavior; its toolbar setting controls the built-in swap.

The official public server defaults in `libs/hbb_common` are unchanged.

## Linux x64

The `linux-x64` workflow target builds on `ubuntu-22.04` (inside the `ubuntu18.04` container for the core binary and Flutter bundle, matching upstream glibc compatibility) with Rust 1.75.0, Flutter 3.24.5, the default Flutter bridge, and `x64-linux` vcpkg dependencies. It produces three isolated packages with SHA-256 files:

- `RustDeskMCP-1.5.5-x86_64.AppImage` (portable cross-distro build, recommended for Arch/Omarchy coexistence)
- `rustdeskmcp-1.5.5-1-x86_64.pkg.tar.zst` (native Arch Linux / Omarchy package)
- `RustDeskMCP-1.5.5-x86_64.deb` (independent Debian/Ubuntu package)

All three use the `rustdeskmcp` executable name, `RustDeskMCP` app identity (`~/.config/rustdeskmcp`, `~/.local/share/logs/RustDeskMCP`, `/tmp/RustDeskMCP-*`, `rustdeskmcp://`, D-Bus name `org.rustdesk.rustdeskmcp`), and `/usr/lib/rustdeskmcp/libdrmtap.so.0` to coexist with official `rustdesk`. The packaged `rustdeskmcp.service` is installed passively and is not auto-enabled or auto-started by install hooks.

For Omarchy / Hyprland (Wayland), the AppImage sets `GDK_BACKEND=x11` (running through XWayland) and preserves host `XDG_DATA_DIRS` for `gdk-pixbuf 2.43+`. If `fuse2` is not installed, launch the AppImage with `--appimage-extract-and-run`.
