[English](README.md) | **简体中文**

# RustDeskMCP

RustDeskMCP 是 [RustDesk 1.5.5](https://github.com/rustdesk/rustdesk/tree/1.5.5) 的修改版分支，集成了源自 [YaoxinCS/RustdeskMCP](https://github.com/YaoxinCS/RustdeskMCP) 的 MCP 支持。本项目遵循 [AGPL-3.0](LICENCE) 许可证，与官方 RustDesk 无关联。归属说明见 [NOTICE.md](NOTICE.md)。

请仅在获得授权的系统上使用本软件。用户须对其滥用行为负责。

## 与上游版本的区别

- 内置可选的 Streamable HTTP MCP 服务器，地址为 `http://127.0.0.1:59940/mcp`，提供桌面和终端工具。在 **设置 → 安全 → 启用 MCP 服务器** 中启用。服务器拒绝带 `Origin` 请求头的请求。
- 在 macOS、Windows 和 Linux 上使用独立的应用、配置和服务标识，可与官方 RustDesk 并存。
- Windows 客户端控制 macOS 时，若关闭 **Swap control-command key**，Alt 和 Win 修饰键会交换。MCP 输入绕过此映射和内置交换功能。

## 下载与安装

从 [RustDeskMCP 发布页面](https://github.com/light-cheng/rustdesk-mcp/releases)下载软件包。

- **macOS**（Apple Silicon / arm64，macOS 12.3 及以上）：下载 `RustDeskMCP-1.5.5-aarch64.dmg`，将应用复制到 `/Applications`。应用使用 ad-hoc 签名，未经过 Developer ID 公证。首次启动时，运行 `xattr -cr /Applications/RustDeskMCP.app`，或在 **系统设置 → 隐私与安全性** 中允许打开。
- **Windows**（x64 便携版）：将 `RustDeskMCP-windows-x64-1.5.5.zip` 解压到独立文件夹，直接运行 `RustDeskMCP.exe`，不要重命名。
- **Linux**（x86_64）：跨发行版便携包为 `RustDeskMCP-1.5.5-x86_64.AppImage`；Arch / Omarchy 使用 `rustdeskmcp-1.5.5-1-x86_64.pkg.tar.zst`；Debian / Ubuntu 使用 `RustDeskMCP-1.5.5-x86_64.deb`。AppImage 为 XWayland / Hyprland 设置 `GDK_BACKEND=x11`；未安装 `fuse2` 时可使用 `--appimage-extract-and-run` 启动。软件包被动安装 `rustdeskmcp.service`，不会自动启用或启动。

## 快速开始

1. 启动 RustDeskMCP，在 **设置 → 安全 → 启用 MCP 服务器** 中启用服务。
2. 使用原生 MCP 客户端通过 Streamable HTTP 连接 `http://127.0.0.1:59940/mcp`。
3. 使用 MCP 工具打开桌面或终端会话。完整工具参考和工作流程见 [docs/RustDeskMCP.md](docs/RustDeskMCP.md)。

也可以通过 [GitHub Actions 工作流](.github/workflows/rustdeskmcp-build.yml)手动启动构建。
