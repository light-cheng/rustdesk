**English** | [简体中文](README.zh-CN.md)

# RustDeskMCP

RustDeskMCP is a modified fork of [RustDesk 1.5.5](https://github.com/rustdesk/rustdesk/tree/1.5.5) with MCP support derived from [YaoxinCS/RustdeskMCP](https://github.com/YaoxinCS/RustdeskMCP). It is distributed under [AGPL-3.0](LICENCE) and is not affiliated with official RustDesk. See [NOTICE.md](NOTICE.md) for attribution.

Use this software only on systems you are authorized to access. The user is responsible for any misuse.

## Differences from upstream

- An opt-in, embedded Streamable HTTP MCP server at `http://127.0.0.1:59940/mcp` provides desktop and terminal tools. Enable it in **Settings → Security → Enable MCP server**. Requests with an `Origin` header are rejected.
- Separate app, configuration, and service identities allow installation alongside official RustDesk on macOS, Windows, and Linux.
- When a Windows client controls macOS, Alt and Win modifiers are exchanged when **Swap control-command key** is off. MCP input bypasses this mapping and the built-in swap.

## Download & Install

Download packages from [RustDeskMCP releases](https://github.com/light-cheng/rustdesk-mcp/releases).

- **macOS** (Apple Silicon / arm64, macOS 12.3+): download `RustDeskMCP-1.5.5-aarch64.dmg` and copy the app to `/Applications`. The app is ad-hoc signed and is not Developer ID notarized. For the first launch, run `xattr -cr /Applications/RustDeskMCP.app` or allow it in **System Settings → Privacy & Security**.
- **Windows** (x64 portable): extract `RustDeskMCP-windows-x64-1.5.5.zip` to its own folder and run `RustDeskMCP.exe` without renaming it.
- **Linux** (x86_64): use `RustDeskMCP-1.5.5-x86_64.AppImage` for a cross-distro portable build, `rustdeskmcp-1.5.5-1-x86_64.pkg.tar.zst` for Arch / Omarchy, or `RustDeskMCP-1.5.5-x86_64.deb` for Debian / Ubuntu. The AppImage sets `GDK_BACKEND=x11` for XWayland / Hyprland; use `--appimage-extract-and-run` if `fuse2` is absent. The packaged `rustdeskmcp.service` is installed passively, without being enabled or started automatically.

## Quick Start

1. Start RustDeskMCP and enable **Settings → Security → Enable MCP server**.
2. Connect a native MCP client using Streamable HTTP at `http://127.0.0.1:59940/mcp`.
3. Open a desktop or terminal session through the MCP tools. See [docs/RustDeskMCP.md](docs/RustDeskMCP.md) for the tool reference and workflows.

Builds can also be started manually with the [GitHub Actions workflow](.github/workflows/rustdeskmcp-build.yml).
