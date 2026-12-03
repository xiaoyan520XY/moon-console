# 🌙 Moon Console · 月宫总台

**English** · [简体中文](README.zh-CN.md) · [Español](README.es.md)

> **Download & run.** Your Gmail and Google Classroom, in one desktop window.

**Version 1.0 · 2026-11-30** · Made by **Yankai Wu · Xiaoyanjs** · Built with **Cherry Studio** · Model **DeepSeek V4.1F**

<p align="center">
  <img src="logo.png" width="120" alt="Moon Console">
</p>

---

## Download

| Platform | File | Size |
|---|---|---|
| macOS (Apple Silicon / M-series) | **MoonConsole-1.0-macOS-arm64.zip** | 37 MB |
| Windows (64-bit) | **MoonConsole-1.0-Windows-x64.zip** | 32 MB |
| Chromebook (ChromeOS Linux container) | **MoonConsole-1.0-Chromebook.zip** | 83 MB |

👉 **Go to [Releases](../../releases) → latest version → download the zip for your platform.**
(Packages are large, so they are not stored in git history.)

You need **Microsoft Edge** or **Google Chrome** installed (one of them is enough). The Node runtime is bundled.

## Install

### macOS
1. Unzip, then run **`安装.command`** (double-click; if macOS blocks it, right-click → Open)
2. Open “月宫总台” from `~/Applications`
3. On first launch macOS asks for calendar access — choose **Allow Full Access** if you want the calendar module

### Windows
1. Unzip, then double-click **`Install.bat`**
2. Double-click the “月宫总台” shortcut on your desktop
3. If it does not start, run **`诊断.bat`** (diagnostics) — it lists exactly what is missing

### Chromebook
```bash
# Settings → About ChromeOS → Developers → turn on Linux development environment
cd ~/Downloads/MoonConsole
bash install.sh
bash start-demo.sh      # try the UI first, no account needed
bash start-real.sh      # connect your own account (needs: sudo apt install chromium)
```

## First run

1. Top right **⚙ → Account**: pick your browser (Edge / Chrome) → **Sign in / switch** → sign in with **your own** Google account
2. **⚙ → Model**: choose a provider (DeepSeek / OpenAI / Claude / Gemini / Qwen / Zhipu / SiliconFlow / OpenRouter / local Ollama), paste your API key, hit **Test**
3. Back to the main view, press ↻

## What it does

| Module | Features |
|---|---|
| 📮 **Mail** | Inbox / unread / starred / sent, search, read, reply & forward, mark-all-read |
| 🎓 **Classroom** | Course → coursework → assignment, three levels deep; read attachment text in place |
| 📋 **To-do** | Outstanding work grouped by due date, copy as a list |
| 🗓 **Calendar** | Year / month / week / day views + agenda; write due dates into Apple Calendar |
| 💬 **Ask** | Standalone AI chat, can attach an assignment as context |
| ✨ **Study guide** | Reads attachments and writes a guided (not copy-paste) study guide |
| 🌐 **Three languages** | 中文 / English / Español, including date formats and AI prompts |
| 🔤 **Auto-translate** | Mail bodies and assignments translated into your UI language |
| 🎨 **Personalization** | Light / dark / system, 6 accent colors + picker, text size, density |

## Privacy

- **Collects nothing.** All data stays on your machine.
- **Ships with no accounts.** No email, password, or calendar data is included.
- **Your key, your file.** Stored only in `~/.cherry-edge/manager/.state/settings.json` (mode 600).
- The browser runs from an **isolated automation profile** — your everyday browser is untouched.

## Platform matrix

| Feature | macOS | Windows | Chromebook |
|---|---|---|---|
| Native window shell | ✅ | browser app window | browser tab |
| Apple Calendar read/write | ✅ | ❌ | ❌ |
| PDF / docx text extraction | ✅ | ❌ | ❌ |
| One-click update | ✅ | manual overwrite | manual overwrite |
| Silent mode (hidden browser) | ✅ | ❌ | ❌ |
| Demo mode (no account) | ✅ | ✅ | ✅ |

## Feedback

Open an Issue and include: your OS version, and the output of `诊断.bat` (Windows) or `/tmp/moon-console.log` (macOS).

## License

Free to use. **Source code is not public.** See [LICENSE.txt](LICENSE.txt).
Copyright © 2026 Yankai Wu, Xiaoyanjs. Reverse engineering, redistribution or commercial use is not permitted.
