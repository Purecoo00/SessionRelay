<p align="center"><img src="docs/art/banner.png" alt="Session Relay：Claude 审查，Codex 执行，循环自动运转" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-D97757"></a>
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-111111?logo=apple&logoColor=white">
  <img alt="Windows 10+" src="https://img.shields.io/badge/Windows-10%2B-0078D4?logo=windows&logoColor=white">
  <img alt="SwiftUI" src="https://img.shields.io/badge/SwiftUI-F05138?logo=swift&logoColor=white">
  <img alt="PySide6" src="https://img.shields.io/badge/PySide6-41CD52?logo=qt&logoColor=white">
  <img alt="Python 3" src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-tools-444444">
</p>

<p align="center"><a href="README.md">English</a> · <b>中文</b></p>

Session Relay 是一个支持 macOS 和 Windows 的桌面工具，帮你把 **Claude Code** 会话和 **Codex** 会话之间的工作闭环跑起来。Claude 审查进展并写出下一条指令，Codex 执行，回执再交回 Claude 审查。你不用再在两个窗口之间手动复制 prompt 和输出。

> **非官方项目。** Session Relay 是独立的社区项目，与 Anthropic 和 OpenAI 没有任何关联，也未获得它们的认可或支持。Claude 和 Claude Code 是 Anthropic 的商标，Codex 是 OpenAI 的商标。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/chat-dark-zh.png">
  <img alt="Session Relay 以对话形式展示接力：Claude 的审查、发给 Codex 的指令、Codex 的回执" src="docs/screenshots/chat-light-zh.png">
</picture>

## 亮点

- **始终在一个对话里。** 原会话接力让每一次审查都留在你平时用的 Claude 桌面窗口里，会话不会分叉，也不会藏在别的进程里。
- **闭环自动运转。** Claude 用 MCP 工具派单，后台进程驱动 Codex 执行，回执回来时自动唤醒 Claude 做下一轮审查。
- **多组配对并行。** 每个项目、每条工作线都可以有自己的配对，同一个项目里也可以有好几组。每组配对有各自的 Codex 会话、审查会话、任务文档和记录。
- **默认就有保护。** 有轮数上限和暂停开关，而且上一份回执收取之前不会派出下一条指令。
- **全程有记录。** 每一轮的指令、完整回执、审查和结论都保存在你的项目里。
- **桌面应用。** macOS 使用 SwiftUI，Windows 使用 PySide6，均支持浅色和深色模式及中英文界面。

## 工作方式

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/art/flow-dark-zh.png">
  <img alt="接力循环：Claude Code 审查并调用 send_to_codex，Codex 执行指令，回执交回 Claude" src="docs/art/flow-light-zh.png">
</picture>

每一轮分三步：

1. **Claude 审查**：指挥者阅读最新回执、核对证据，并更新项目里的 Markdown **任务文档**。
2. **Codex 执行**：Claude 写出的下一条指令被投递给绑定的 Codex 会话。
3. **回执交回**：Codex 的输出连同命令和改动一起保存下来，交给 Claude 做下一轮审查。

有两种运行方式。

| | 原会话接力（推荐） | App 驱动 |
|---|---|---|
| 谁来审查 | 你在 Claude 桌面窗口里的 Claude Code 会话 | App 通过命令行续接 Claude 会话 |
| 在哪里看审查 | 就在你平时用的那个桌面对话里 | App 的「对话」页 |
| 怎么派单 | Claude 调用 MCP 工具 `send_to_codex` | 每轮审查后由 App 投递 |

## macOS 环境要求

- macOS 14 或更新版本，装好 Apple 命令行开发工具（`xcode-select --install`）
- `/usr/bin/python3`，随命令行工具一起提供
- [Claude Code](https://claude.com/claude-code)，已在本机登录
- Codex 桌面版或 CLI，并且已经有这个项目的会话

## 在 macOS 构建

```sh
cd /path/to/SessionRelay
./build.sh                      # 安装到 ~/Applications/Session Relay.app
./build.sh /path/to/Output.app  # 或者构建到指定位置
```

构建产物只做了本机临时签名，没有经过公证。从别处下载的副本会被 Gatekeeper 拦下，所以请从源码构建。

## Windows 安装与运行

安装并登录 [Claude Code](https://code.claude.com/docs/zh-CN/setup) 和 Codex。应用从 Windows 的 `PATH` 查找 `claude` 和 `codex`。安装 Git for Windows，以便原会话接力通过 Claude Code 的 Bash 工具运行等待命令。要在桌面对话里审查，请使用 Claude Desktop。

从[最新 Release](https://github.com/Purecoo00/SessionRelay/releases/latest) 下载 `Session-Relay-<版本>-Windows-x64.zip`，把完整目录解压到固定位置并打开 `Session Relay.exe`。包内自带 Python worker。从源码运行或自行打包时，在仓库目录用 PowerShell 执行：

```powershell
py -3.13 -m venv .venv
.venv\Scripts\python.exe -m pip install -r windows/requirements.txt
.venv\Scripts\python.exe -m windows.app
.venv\Scripts\python.exe -m PyInstaller --noconfirm windows/session-relay.spec
& '.\dist\Session Relay\Session Relay.exe'
```

Windows 的应用设置和会话锁在 `%APPDATA%\Session Relay`。Claude Code 使用 `%USERPROFILE%\.claude` 或 `CLAUDE_CONFIG_DIR`。Claude Desktop 元数据从 `%APPDATA%\Claude` 或 Claude MSIX 包重定向后的 Roaming 目录读取。若安装使用其他数据目录，启动前设置 `SESSION_RELAY_CLAUDE_DESKTOP_DIR`。

在 macOS 上预览 Windows 界面时，创建 `.venv` 并安装 `windows/requirements.txt`，然后用 `.venv/bin/python -m windows.app --demo --lang zh` 启动，英文用 `--lang en`。加上 `--snapshot dist/windows-screenshots` 即可导出两种主题的设置、对话、运行记录、实时审查和提示横幅。

## 快速开始：原会话接力

1. 打开 Session Relay，在侧栏选一组配对，或点 **+** 新建一组，再选择它的**项目目录**和**任务文档**。点「新建…」可以直接在 App 里写一份，它会保存到项目的 `docs` 文件夹并自动选中。也可以选项目里任何一个 Markdown 文件，指挥者每轮都会阅读并更新它，例如 `/path/to/project/docs/task.md`。
2. 从项目的会话列表里选 **Codex 会话**，或粘贴它的 ID 或链接；再选负责审查的 **Claude Code 会话**，设好轮数上限。
3. 点「启用原会话接力」。App 会绑定 Codex 会话，并在本机为这个项目注册 `codex_relay` MCP 工具（Claude Code 的本机作用域）。不需要写 `.mcp.json`，仓库里也不会留下任何本机路径。
4. 在审查会话里开一轮新对话，让工具加载进来。
5. 让 Claude 审查后用 `send_to_codex` 派单。之后每一轮是这样的：
   - `send_to_codex` 把指令交给一个后台进程，由它负责这个 Codex 回合直到结束。工具会立刻返回。
   - Claude 在后台运行工具给出的 `relay.py wait …` 命令，然后结束这轮回复。这期间你可以照常对话。
   - Codex 完成后，等待命令退出。桌面 App 会带着回执唤醒 Claude，Claude 审查、更新任务文档，再决定下一步。

### 同一项目里的多组配对

同一个项目里的配对共用一次 `codex_relay` 注册。Claude Code 会告诉工具是哪个会话在调用，工具据此把指令派给这个会话所在的配对，所以每组配对要选定各自的 Claude Code 会话。项目里只有一组配对时，任何会话都可以派单，和以前一样。

### 保护机制

- 上一份回执收取之前，不能再派单。
- 在 App 里点「暂停派单」后不会再派新单，正在执行的 Codex 回合照常完成。
- 达到轮数上限时，Claude 会停下来问你，你同意后它才调用 `start_new_run`。选「不设上限」可以让 Claude 自由规划，接力只会在任务完成、需要你确认或你暂停派单时停下。
- 每次派单可以在桌面窗口里逐次批准，也可以设成全自动。
- `relay_status` 会显示绑定的会话、任务文档、已用轮数，以及还没收取的回执。

### 换一台 Mac

装好 App，选好项目和任务文档，粘贴这台 Mac 上的 Codex 会话 ID，再点「启用原会话接力」，注册会自动重新完成。不用 App 的话，也可以在项目目录里手动注册：

```sh
claude mcp add -s local codex_relay -- /usr/bin/python3 -B /path/to/SessionRelay/relay_mcp.py --live --project /path/to/project
```

## App 驱动

选择「App 驱动」时，由 App 来跑整个循环：每次审查都通过命令行续接 Claude Code 会话。选好指挥者、起点（「最新执行回执」「从目标开始」或「继续上次」）和轮数上限，再点「开始接力」。

这些审查轮次不会出现在 Claude 桌面窗口里，可以在「对话」页查看。为了让两边保持同步，App 会做三件事：把摘要写进 `.session-relay/LATEST.md`；把你在桌面窗口最近说的话带进下一次审查；桌面窗口 5 分钟内用过这个会话时先暂停。

## 运行记录

所有记录都保存在项目的 `.session-relay/` 目录里，这个目录会自动被 git 忽略。每一轮的 prompt、完整回执、审查和结论都在里面。超过 90 KB 的回执还会拆成每页 16 KiB 的分页，方便 Claude 读取。点「运行目录」可以在 Finder 或文件资源管理器里打开当前这次运行。

## 语言

App 和它的提示信息跟随系统语言（中文或英文）。在 macOS 上可以单独指定：

```sh
defaults write local.sessionrelay.mac AppleLanguages '("zh-Hans")'
```

在 Windows 上设置 `SESSION_RELAY_LANG` 后重启 App。原会话接力的 MCP 服务器和等待命令也读取这个变量：

```powershell
setx SESSION_RELAY_LANG zh
```

## 已知限制

Session Relay 用到的几项接口都没有为这种用途提供稳定版本，Claude Code 或 Codex 更新后可能失效：

- Codex App Server 协议（`codex app-server`）和 `codex queue`，用来读取 Codex 回合、投递指令；
- Claude Code 的本地会话记录和 Claude 桌面版的会话元数据，用来列出会话、把桌面对话带进审查、检测桌面活动；
- Claude Code 的 `stream-json` 输出和 `claude mcp add`。

同一个 Codex 会话或 Claude Code 会话同时只能参与一个正在运行的接力。已在 macOS 27、2026 年末的 Codex 和 Claude Code 版本上测试过。Windows 版在 `windows-latest` 上通过同一套测试，并在 Windows 真机上配合 Codex 验证过；其中依赖 Claude Code 的部分（会话发现、登录、原会话接力的等待命令和 App 驱动运行）目前只经过模拟程序测试。

## 开发

```sh
/usr/bin/python3 -B -m unittest -v test_relay   # 用本地模拟 CLI 跑协议测试
```

演示模式用示例数据渲染界面，不会读取你的会话。设置 `SESSION_RELAY_SNAPSHOT` 时，它会把每个页面的浅色和深色截图导出到指定目录，然后退出。`docs/screenshots/` 里的截图就是这样生成的：

```sh
SESSION_RELAY_DEMO=1 SESSION_RELAY_SNAPSHOT=/path/to/shots \
  "$HOME/Applications/Session Relay.app/Contents/MacOS/SessionRelay" -AppleLanguages "(zh-Hans)"
```

各文件的作用见[英文 README](README.md#development)。

## 许可证

[MIT](LICENSE)
