**English** | [简体中文](#简体中文)

# Hi, I'm Ray Cheng

Accounting analytics student at HKU Business School | I use AI to smooth out everyday workflows — local-first tools that run entirely on your own machine.

## About me

- Pursuing the Master of Accounting Analytics (MAA) at HKU Business School (Class of 2027)
- Finance graduate of the University of Technology Sydney (Distinction) and Shanghai University
- I like tools that stay on your own machine: a single script or exe when the job is small, a complete local stack (web player + local vision model + OCR + progress dashboard) when the job is big
- What I keep coming back to: using AI to smooth out everyday workflows — media archiving and search, creator attribution from watermarks, schedules and chat backups, Windows automation
- Interested in data analytics, finance automation, AI-assisted workflows, and making everyday workflows a little smoother
- Everything here is **local-first**: no telemetry, no cloud account required, your data stays on your machine

## Featured projects

These projects share one idea: **use AI to assist everyday workflows** — archiving what you care about, turning mail into a schedule, backing up chats, managing windows and files — with everything running locally on your own machine.

> **Flagship: [FrameVault](https://github.com/YuiRCheng/framevault)** — my most complete project: a self-hosted personal media archive with local VLM auto-tagging, watermark-OCR creator attribution, content filtering, a responsive web player and a live tagging/task dashboard.

| Project | What it does | Stack |
| --- | --- | --- |
| **[FrameVault](https://github.com/YuiRCheng/framevault)** | Self-hosted personal media archive: aggregates X / Telegram / local folders / personal albums, auto-tags with a local Qwen3-VL model, attributes creators via watermark OCR + metadata (multi-account merge, aliases, creator roles, co-credit), keeps memes/stickers out with a content gate, and serves a responsive web player plus a live tagging & task dashboard. Zero-dependency Python server, local models only. | Python · SQLite |
| [MailSchedule](https://github.com/YuiRCheng/mail-schedule-kit) | Turns your Gmail inbox into an automated schedule: watches new mail in real time (IMAP IDLE), uses any OpenAI-compatible AI API to classify and extract events, deadlines and links, writes a local SQLite schedule DB, pushes confirmed events to Google Calendar, and renders a filterable HTML daily report. Single-window desktop app with a built-in settings page (connectivity tests for AI / Gmail / Google OAuth), English/Chinese UI, light/dark themes. | Python · PyInstaller |
| [AI Chat Sync](https://github.com/YuiRCheng/ai-chat-sync) | Local-first Chrome extension + tiny Python helper that incrementally backs up your Gemini and Doubao web conversations into clean, human-readable Markdown files on disk. No cloud account, no telemetry. | JavaScript · Python |
| [AuraWall](https://github.com/YuiRCheng/aurawall) | Switches and rotates your Windows wallpaper to follow the system light/dark theme — pure PowerShell + WinForms, zero dependencies, tray icon, desktop context menu, bilingual console. | PowerShell · WinForms |
| [TrayKeep](https://github.com/YuiRCheng/traykeep) | Hides selected Windows apps to the system tray on close or minimize instead of quitting — per-app tray icon, real quit stays easy, Chromium/Electron custom title bars supported. | C# · WinForms |
| [VirtuScreen](https://github.com/YuiRCheng/virtuscreen) | Switches your physical monitors to a single 1920×1080 virtual display with one click and restores the exact layout afterwards — safe restore on exit/reboot, global hotkeys, bring-windows-back helper. | C# · WinForms |
| [PocketShare](https://github.com/YuiRCheng/pocketshare) | Shares selected Windows folders and files with your phone over LAN or Tailscale via HTTP — junction/symlink based, never moves your originals, built-in search and theme/language switch. | Python |

## How I build

- **Zero-dependency by default**: built-in PowerShell / .NET / Python stdlib first; single exe or single script when it helps
- **Local-first & private**: files on disk, no telemetry, no required account
- **Finishing touches matter**: tray icons, global hotkeys, dark/light themes, English/中文 UI, and an in-app settings page with connection tests
- **Boring reliability**: idempotent writes, safe restore paths, clear error messages
- **Local models first**: vision tagging, OCR and content filtering run on your own GPU/CPU — the core workflow needs no cloud API

## Toolbox

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)

---

## 简体中文

# 你好，我是 Ray Cheng

会计分析方向学生 @ 香港大学经管学院 | 我用 AI 辅助日常生活中的工作流：工具都在自己电脑上，本地优先。

## 关于我

- 就读于香港大学经管学院，会计分析硕士（MAA，2027 届）
- 悉尼科技大学（Distinction）与上海大学金融学专业毕业
- 喜欢把工具留在自己电脑上：小任务就一个脚本或单 exe（无安装器、不臃肿），大任务就搭一套本地完整链路（网页播放器 + 本地视觉模型 + OCR + 进度看板）
- 反复在做的方向：用 AI 辅助日常生活中的工作流——影像典藏与检索、从水印和元数据里做创作者归属、日程与对话备份、Windows 自动化
- 对数据分析、财务自动化、AI 辅助工作流程感兴趣，喜欢把日常流程打磨得更顺滑
- 这里的一切都**本地优先**：无遥测、无需云账号，数据留在你自己的电脑上

## 精选项目

这些项目的共同点：**用 AI 辅助日常生活中的工作流**——资料典藏与检索、邮件变日程、对话备份、屏幕与文件管理……而且都跑在你自己的电脑上。

> **旗舰项目：[FrameVault 帧藏](https://github.com/YuiRCheng/framevault)** —— 目前做得最完整的一个：本地影像典藏、智能打标与创作者署名工作台，覆盖多来源聚合、本地 VLM 打标、水印 OCR 创作者归属、内容过滤、响应式网页播放器与实时打标/任务看板。

| 项目 | 做什么 | 技术栈 |
| --- | --- | --- |
| **[帧藏 FrameVault](https://github.com/YuiRCheng/framevault)** | 本地影像典藏、智能打标与创作者署名工作台：聚合 X / Telegram / 本地目录 / 个人相册，本地 Qwen3-VL 自动打多维标签，OCR 水印 + 元数据归属创作者（多账号合并、别名、角色体系、联合创作归属），内容过滤闸门挡表情包/贴纸，响应式网页播放器 + 实时打标与任务看板。纯标准库服务端，模型全部本地运行。 | Python · SQLite |
| [邮件日程 MailSchedule](https://github.com/YuiRCheng/mail-schedule-kit) | 把 Gmail 收件箱变成自动化日程：IMAP IDLE 实时监听新邮件，调用任意 OpenAI 兼容 AI 接口分类并抽取活动/截止时间/链接，写入本地 SQLite 日程库，把确定的日程幂等推送到 Google 日历，并生成可筛选的 HTML 日程日报。单窗口桌面应用，内置设置页（AI / Gmail / Google OAuth 三项连通测试）、中英文界面、浅/深色主题。 | Python · PyInstaller |
| [AI 对话同步 AI Chat Sync](https://github.com/YuiRCheng/ai-chat-sync) | 本地优先的 Chrome 扩展 + Python 小助手：把 Gemini 与豆包网页对话增量备份为磁盘上的 Markdown 文件。无云账号、无遥测。 | JavaScript · Python |
| [氛围壁纸 AuraWall](https://github.com/YuiRCheng/aurawall) | 跟随系统浅/深色模式自动切换与轮换桌面壁纸——纯 PowerShell + WinForms，零依赖，托盘图标、桌面右键菜单、中英双语控制台。 | PowerShell · WinForms |
| [托盘驻留 TrayKeep](https://github.com/YuiRCheng/traykeep) | 让选定的 Windows 应用在点关闭或最小化时隐藏到系统托盘而不是退出——每个应用独立托盘图标，真退出仍然方便，支持 Chromium/Electron 自定义标题栏。 | C# · WinForms |
| [虚拟屏控 VirtuScreen](https://github.com/YuiRCheng/virtuscreen) | 一键把物理显示器切换为单个 1920×1080 虚拟显示器，再按一次恢复原来的布局——退出/重启安全恢复、全局热键、窗口召回助手。 | C# · WinForms |
| [私链快享 PocketShare](https://github.com/YuiRCheng/pocketshare) | 通过 HTTP 把选定的 Windows 文件夹与文件共享给手机（局域网或 Tailscale）——基于目录联接/符号链接，不移动原文件，内置搜索、主题与语言切换。 | Python |

## 我的做法

- **默认零依赖**：优先使用系统自带 PowerShell / .NET / Python 标准库；需要时做成单 exe 或单脚本
- **本地优先与隐私**：文件落在本地磁盘，无遥测、无需注册账号
- **细节到位**：托盘图标、全局热键、深浅色主题、中英双语 UI、内置设置页与连通测试
- **可靠的工程习惯**：幂等写入、安全恢复路径、清晰的错误提示
- **本地模型优先**：视觉打标、OCR、内容过滤都用能跑在本机显卡/CPU 上的小模型，核心流程不依赖云端 API

## 工具箱

![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
