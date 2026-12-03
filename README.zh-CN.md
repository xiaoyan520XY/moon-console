# 🌙 月宫总台 · Moon Console

[English](README.md) · **简体中文** · [Español](README.es.md)

> **下载即用**。把 Gmail 与 Google Classroom 收进一页桌面应用。

**版本 1.0 · 2026-11-30** · 制作 **Yankai Wu · Xiaoyanjs** · 使用 **Cherry Studio** · 大模型 **DeepSeek V4.1F**

<p align="center">
  <img src="logo.png" width="120" alt="Moon Console">
</p>

---

## 下载

| 平台 | 文件 | 大小 |
|---|---|---|
| macOS（Apple Silicon / M 系列） | **MoonConsole-1.0-macOS-arm64.zip** | 37 MB |
| Windows（64 位） | **MoonConsole-1.0-Windows-x64.zip** | 32 MB |
| Chromebook（ChromeOS Linux 容器） | **MoonConsole-1.0-Chromebook.zip** | 83 MB |

👉 **进入 [Releases](../../releases) → 最新版本 → 选择对应平台的 zip。**
（安装包体积较大，不放进 git 历史）

需要系统里装有 **Microsoft Edge** 或 **Google Chrome**（二选一即可），Node 运行时已内置。

## 安装

### macOS
1. 解压，双击 **`安装.command`**（若提示无法验证开发者：右键 → 打开）
2. 从 `~/Applications` 打开「月宫总台」
3. 首次启动会请求日历权限——要用日历模块就点**允许完全访问**

### Windows
1. 解压，双击 **`Install.bat`**（或中文名 `安装.bat`）
2. 双击桌面上的「月宫总台」
3. 启动不顺利就跑 **`诊断.bat`**，它会列出缺什么

### Chromebook
```bash
# 设置 → 关于 ChromeOS → 开发者 → 打开 Linux 开发环境
cd ~/Downloads/MoonConsole
bash install.sh
bash start-demo.sh      # 先用演示数据体验，不需要账号
bash start-real.sh      # 连自己的账号（需先 sudo apt install chromium）
```

## 第一次使用

1. 右上 **⚙ → 账号**：选浏览器（Edge / Chrome）→ **登录 / 换号** → 登**你自己的** Google
2. **⚙ → 模型**：选服务商（DeepSeek / OpenAI / Claude / Gemini / 通义 / 智谱 / 硅基流动 / OpenRouter / 本地 Ollama），粘 API Key，点**测试连接**
3. 回主界面点 ↻

## 能做什么

| 模块 | 功能 |
|---|---|
| 📮 **邮件** | 收件箱 / 未读 / 星标 / 已发送、搜索、读信、回复转发、一键已读 |
| 🎓 **课堂** | 课程 → 课业 → 作业详情三层钻取，附件原文就地读 |
| 📋 **待办** | 未交作业按截止分组，一键复制清单 |
| 🗓 **日历** | 年 / 月 / 周 / 日四档 + 日程视图，可把作业截止写进 Apple 日历 |
| 💬 **问答** | 独立 AI 对话，可携带作业上下文 |
| ✨ **解答指南** | 读附件正文，生成思路引导式指南（不给可照抄答案） |
| 🌐 **三语界面** | 中文 / English / Español，含日期格式与 AI 提示词 |
| 🔤 **自动翻译** | 邮件与作业内容自动译成界面语言 |
| 🎨 **个性化** | 昼夜三态、6 色主色 + 取色器、字号、密度 |

## 隐私

- **不收集任何信息**，所有数据只在本机流转
- **不含任何账号数据**：应用里没有邮箱、密码或日历数据
- **密钥自填**：只存本机 `~/.cherry-edge/manager/.state/settings.json`（权限 600）
- 浏览器使用**独立的自动化配置目录**，不影响你日常用的那份

## 平台差异

| 功能 | macOS | Windows | Chromebook |
|---|---|---|---|
| 原生窗口外壳 | ✅ | 浏览器应用窗口 | 浏览器标签页 |
| 读写 Apple 日历 | ✅ | ❌ | ❌ |
| PDF / docx 抽取文字 | ✅ | ❌ | ❌ |
| 一键升级 | ✅ | 手动覆盖 | 手动覆盖 |
| 静默运行（隐藏浏览器） | ✅ | ❌ | ❌ |
| 演示模式（无需账号） | ✅ | ✅ | ✅ |

## 反馈

提 Issue 时请附：系统版本，以及 `诊断.bat` 的输出（Windows）或 `/tmp/moon-console.log`（macOS）。

## 许可

免费使用。**源码不公开**。完整许可见 [LICENSE.txt](LICENSE.txt)。
Copyright © 2026 Yankai Wu, Xiaoyanjs. 禁止反编译、再分发或商用。
