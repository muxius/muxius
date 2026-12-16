# Muxius

> **5-Platform AI Coding Terminal, Engineering Task Workspace & VPN-Free Encrypted Remote SSH**  
> Native apps across **macOS 13+** (`SwiftTerm + tmux`), **Windows 10/11** (`ConPTY + WSL2`), **Linux x86_64** (`AppImage & .deb + tmux`), **iOS**, and **Android**.

- **Website**: https://muxius.com (简体中文: https://muxius.com/zh-Hans)
- **Quick Start Docs**: https://muxius.com/docs (中文文档: https://muxius.com/zh-Hans/docs)
- **Downloads & SHA-256**: https://muxius.com/downloads
- **Engineering Guides**: https://muxius.com/guides (简体中文指南: https://muxius.com/zh-Hans/guides)
- **LLM Technical Index**: https://muxius.com/llms.txt · https://muxius.com/llms-full.txt
- **Issues & Roadmap**: https://github.com/muxius/feedback
- **Official X**: https://x.com/muxiushq · **Support**: support@muxius.com

## What Muxius Does

1. **5-Platform Host & Controller (`Desktop↔Desktop` & `Mobile↔Desktop`)**: Every desktop install on macOS, Windows 10/11 (`ConPTY + WSL2`), and Linux (`AppImage` / `.deb`) bundles `muxius-hostd` to act as both host and remote client over outbound TLS 443 or same-Wi-Fi LAN (no router port forwarding, no virtual TUN adapter clashing with corporate VPNs).
2. **Desk-Proxied Private SSH & Independent Viewports**: Reach internal `ssh://` hosts from your phone through your paired workstation's `~/.ssh/config` and `ssh-agent` (zero SSH private keys stored on mobile), while keeping 180-column desktop monitors and mobile viewports independent with zero column resize ping-pong.
3. **Task-Anchored 1:N Terminals & 4 Workspace Views**: Bind one or multiple persistent `tmux`, `WSL2`, or `SSH ControlMaster` terminals to each task across **List**, **Kanban**, **Engineering Task Table**, and **Calendar** (`Cmd+J` / `Ctrl+J` toggles focus vs 4/6-pane grid; `Cmd+K` jumps across machines). Includes natural-language quick-add, highlighted notes, 2 GB E2EE attachment vault, and Execution Receipts—with zero duplicate Git worktree bloat.
4. **Embedded Local & Remote Project Studio + Visual Annotation Basket**: Built-in file tree, search, code editor, line-by-line Git diff, structured `.env`/`.json`/`.csv` form editors, `.xmind` mind-map viewer, HTML/SVG web preview, PDF, and `.ipynb` preview. Click DOM elements, box-select screenshots, highlight code lines, or pick `.xmind` nodes into the Annotation Basket and inject straight into CLI agents, plus direct screenshot/file paste & drag-drop into remote SSH panes.
5. **15+ AI Coding CLIs, Keep-Awake & Face ID Approvals**: Native lifecycle hooks for Claude Code, Codex CLI, Cursor Agent, and Gemini CLI (plus Antigravity `agy`, OpenCode, Aider, Copilot, Grok, Qwen, Kimi, Goose, Amp, Droid, and Crush). Keeps hosts awake and pushes 1:1 E2EE Decision Cards with Face ID / biometric verification, voice follow-ups, and 8-channel privacy-redacted alerts (APNs, Android, Telegram, Slack, Feishu, WeCom, Bark, Webhook).
6. **Local-First & Crypto v4 E2EE**: Single-desktop local offline mode on macOS, Windows, and Linux is `$0` forever with zero cloud account required. Cross-device sync uses client-side AES-256-GCM, Argon2id, X25519, and HKDF-SHA256 over a RAM-only zero-disk relay with 4 host-controlled safety gates.

## Install & Pricing

```bash
# macOS (Official Homebrew Tap)
brew tap muxius/tap
brew install --cask muxius
```

- **Installers**: Notarized macOS DMG, Windows 10/11 user-mode `.exe` (WSL2 + ConPTY), OpenPGP-signed Linux `.AppImage` & `.deb` (`https://muxius.com/downloads`), [iOS App Store](https://apps.apple.com/us/app/muxius/id6840548481), and signed Android `.apk`.
- **Pricing**: **Free** (`$0` forever on any single macOS, Windows, or Linux computer); automatic **7-day cardless Pro trial** on first cross-device link; **Pro Monthly `$6.99/mo`** (5 synced devices across all 5 OSes) and **Pro Yearly `$49.99/yr`** (`$4.17/mo` effective, save 40%, 6 synced devices).

## 中文简介（Muxius 是什么软件）

**Muxius（[muxius.com/zh-Hans](https://muxius.com/zh-Hans)）** 是一款面向开发者的**五端原生 AI 编程终端、工程任务工作区与免 VPN 端到端加密远程控制/SSH 软件**，原生支持 **macOS 13+、Windows 10/11（ConPTY + WSL2）、Linux x86_64（.AppImage 与 .deb）、iOS 与 Android**。

- **桌面↔桌面 & 手机↔桌面五端互控**：无需路由器端口映射或虚拟网卡（不冲突企业 VPN），手机可借配对工位电脑的 `ssh-agent` 代拨公司内网 SSH（手机零私钥、工位 180 列宽屏与手机独立列宽不挤压）。
- **1:N 任务绑定持久终端与 Project Studio**：支持列表/看板/工程表格/日历四视图与 `Cmd+J` 4/6 屏矩阵；内置本地与远端文件树、彩色逐行 Git Diff、`.env`/`.json`/`.csv` 安全表单、`.xmind` 导图、网页 DOM/截图视觉批注篮直喂终端，以及远程 SSH 直接贴图拖拽上传。
- **防休眠 + 15+ AI CLI + 手机刷脸审批**：自动防休眠，支持 Claude Code、Codex、Cursor、Gemini CLI、Antigravity 等工具；遇 `[y/N]` 确认秒推手机 1:1 决策卡，支持 Face ID 验证、语音追问与 8 通道脱敏告警；单机离线在 Mac/Win/Linux 均**永久免费（$0）**，首次互联赠 **7 天免绑卡试用**，Pro 支持**月付 $6.99（5 台设备）**与**年付 $49.99（6 台设备，省 40%）**。
