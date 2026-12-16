# McpNet

<p align="center"><img src="build/appicon.png" width="176" alt="McpNet icon" /></p>

> Windows 桌面网络分析与协议调试工具，整合封包查看、规则处理、插件扩展与本机 MCP 服务。

[繁體中文](README.md) · **简体中文** · [English](README.en.md)

[![Latest release](https://img.shields.io/github/v/release/infycat/McpNet?style=flat-square)](https://github.com/infycat/McpNet/releases) ![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue?style=flat-square) [![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

| 最新稳定版 | 平台 | 直接下载 | 全部版本 |
|---|---|---|---|
| **v1.2.5** · 修复进程捕获、插件导出、设置动画与滚动条抖动 | Windows x64 | [下载 McpNet-v1.2.5-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.2.5/McpNet-v1.2.5-windows-x64.exe) | [全部版本](https://github.com/infycat/McpNet/releases) |

[v1.2.5 更新内容与 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.2.5)

> [!IMPORTANT]
> **安全与免责声明**
>
> - 只在你有权分析的设备与流量上使用本工具。拦截、解密或修改他人流量可能违法或违反服务条款，后果由使用者自负。
> - 修改系统代理、安装本机 CA、加载驱动都会影响本机网络行为；理解影响后再操作。CA 私钥保存在本机配置目录，切勿分享。
> - 抓包内容可能包含账号、token 与个人数据；分享截图、插件或日志前先去标识化。
> - Go 插件在本机运行且没有安全沙箱隔离，只导入并启用可信来源。
> - MCP 服务只绑定 `127.0.0.1:2026`，但本机其他程序也可能连接；只连接可信的 MCP 客户端，不要把“完全允许”当默认。
> - 本项目按“现状”提供，不附任何保证。版本历史见 [CHANGELOG.md](CHANGELOG.md)。

## 系统需求

| 用途 | 需要 |
| --- | --- |
| 下载成品 | Windows x64、WebView2 Runtime；部分拦截场景另需驱动、证书或系统设置，加载驱动需管理员权限 |
| 从源码构建 | Windows、Go 1.23+、Node.js/npm、WebView2 Runtime |

## 快速开始

1. 从上方表格下载最新版 EXE（不要下载 Source code ZIP，那是源码），并核对 Release 页的 SHA-256。
2. 运行 EXE；若出现 UAC，按你的环境判断是否授权。
3. 在界面中自行启动监听；打开程序不会自动开始全系统抓包，系统代理需另外设置。
4. 如需 HTTPS 解密，在 CA 设置生成并应用本机根 CA，再自行决定是否安装到 Windows 受信任根证书存储区。
5. 如需让 AI 客户端连接，在程序设置启用 MCP 后，把以下配置加入支持 Streamable HTTP 的 MCP 客户端：

```json
{
  "mcpServers": {
    "mcpnet": {
      "url": "http://127.0.0.1:2026/mcp"
    }
  }
}
```

健康检查：`http://127.0.0.1:2026/health`。MCP 权限默认逐次询问，详见下方“协议与使用条件”。

McpNet 是以开源和可扩展为核心的 Windows 网络分析工具，由 Go/Wails 后端、Vue 3 界面和 McpNet 核心组成。除 HTTP(S)、WebSocket、TCP、UDP 流量分析、规则和本机 MCP 外，用户还可通过 Go 插件自行打造协议解码、封包条件、数据修改和小型工具界面，不必等待核心内置每项功能。启动应用不会自动开启全系统流量拦截；监听与系统代理由用户分别控制。

### 品牌图标

新版采用方形透明底图标，将“Net”字样直接融入数据包路径与 MCP 连接节点；以青绿渐变为主色，搭配白色连接点、黄色信号段和深色描边，让网络抓包与 MCP 元素更清晰易辨。`build/appicon.png` 是预览源图，Windows/Wails 使用的 `.ico` 资源同步更新为同一设计。

| 类别 | 功能 |
|---|---|
| 流量分析 | HTTP/HTTPS 请求与响应、WebSocket 消息、TCP/UDP 连接与数据 |
| 规则处理 | Hosts、转发／替换、请求和响应处理、证书及脚本设置 |
| 开源插件平台 | 社区 ZIP／文件夹导入、Go hook 自定义判断与封包处理、HTML/JavaScript 插件小窗口 |
| MCP | 本机 HTTP MCP、状态查询、监听控制、系统代理及 UI 命令 |
| 桌面端 | Windows、Wails v2、Vue 3、WebView2；繁中、简中和英文 |

### 架构与流程

```mermaid
flowchart LR
  UI[Vue 3 界面] <-->|Wails 绑定与事件| APP[Go 应用]
  APP --> RULE[规则与配置]
  APP --> PLUG[Yaegi 插件 hook]
  APP --> MCP[本机 MCP HTTP 服务]
  APP --> CORE[McpNet 核心]
  CORE <--> NET[Windows 驱动或代理路径]
  NET <--> TARGET[目标应用与网络]
  MCP <--> CLIENT[本机 MCP 客户端]
  CORE --> EVENT[HTTP / HTTPS / WS / TCP / UDP 事件]
  EVENT --> APP
```

```mermaid
flowchart TD
  A[用户启动监听] --> B[代理或驱动获取流量] --> C{协议识别}
  C -->|HTTP / HTTPS| D[请求、响应与规则处理]
  C -->|WebSocket| E[消息事件与插件 hook]
  C -->|TCP / UDP| F[连接与数据事件]
  D --> G[已启用的规则和插件]
  E --> G
  F --> G
  G --> H[查看、修改或转发] --> I[目标端／客户端]
```

### 功能截图

以下产品截图直观展示主要功能：进程拦截与附近应用列表、程序设置、多色系主题、本地 Go 插件编辑和 MCP 服务设置。

**进程拦截与附近应用列表**

<img src="docs/screenshots/process-interception.png" width="900" alt="进程拦截设置与可选进程列表" />

**程序设置与语言选择**

<img src="docs/screenshots/settings-overview.png" width="900" alt="程序设置总览及繁体中文语言选项" />

**多色系主题**

<img src="docs/screenshots/theme-gallery.png" width="900" alt="深色、浅色与渐变界面主题选择" />

**本地 Go 插件编辑器**

<img src="docs/screenshots/plugin-editor.png" width="900" alt="插件代码编辑器与 McpNet hook API 说明" />

**本机 MCP 服务设置**

<img src="docs/screenshots/mcp-settings.png" width="900" alt="本机 MCP 服务状态、端点与客户端设置 JSON" />

### 开源插件生态：自己动手扩展功能

McpNet 不把功能局限于内置解码器：核心、界面和插件示例以开源方式提供，让用户与社区作者自行开发、分享插件，按自己的协议和工作流程组合工具。开放式插件模式让社区持续补充能力，不必为每种封包格式等待主程序更新。

- **快速分享：** 插件可从 ZIP 或文件夹一键导入，套件包含 `main.go` 和一个 JSON 清单；导入后默认停用，避免来源不明的代码直接运行。
- **自由判断：** Go hook 可按协议、方向、URL、字符串、正则、字节模式或任意自定义条件，检查 HTTP 请求／响应、WebSocket、UDP 等数据。
- **按需处理：** 插件可解码或编码数据、修改符合条件的封包，再交回现有流程转发；用户用 Go 逻辑定义触发条件和处理方式。
- **自定义界面：** 清单可选提供 HTML/JavaScript 小窗口，通过插件 action 与 Go 逻辑交换参数和结果，制作专属操作面板。
- **安全与边界：** Go 插件在本机运行，没有安全沙箱隔离，只导入可信来源；个人插件、密钥和抓包数据保留在本机，仓库仅放通用公开示例。

详细套件格式、hook 示例与 UI API 请参阅 [`plugins/examples/README.md`](plugins/examples/README.md)。

### 思维导图

```mermaid
mindmap
  root((McpNet))
    桌面应用
      Wails v2
      Go 后端
      Vue 3 界面
      WebView2
    流量分析
      HTTP / HTTPS
      WebSocket
      TCP
      UDP
      Windows 驱动与代理
    扩展
      规则与脚本
      Yaegi Go 插件
      个人插件仅本机保存
      公开示例插件
    集成
      本机 HTTP MCP
      JSON-RPC 工具
      状态与监听控制
    发布
      GitHub Releases
      Windows x64 成品
      版本与校验码
      三语文档
```

### 协议与使用条件

| 协议／接口 | 能力 | 条件与限制 |
|---|---|---|
| HTTP | 请求／响应查看、规则、插件 hook、内容编辑 | 流量须通过已启用的监听路径 |
| HTTPS / TLS | TLS/HTTPS 处理、证书管理 | 解密受 CA 信任、证书固定及应用行为影响 |
| WebSocket | 连接与消息查看、消息 hook、编解码处理 | 取决于代理路径及已启用规则／插件 |
| TCP | 连接与数据事件、转发和脚本处理 | 取决于 Windows 驱动或代理设置 |
| UDP | 收发事件和插件 hook | 捕获可能需要驱动、进程配置或代理 |
| MCP | JSON-RPC、工具调用、SSE、健康检查 | 默认仅绑定 `127.0.0.1:2026` |

MCP 地址为 `http://127.0.0.1:2026/mcp`，健康检查为 `/health`。工具可查看捕获元数据、管理插件、操作界面命令，并通过现有会话发送数据，也可新建 HTTP/HTTPS、WebSocket、TCP/UDP 请求。`mcpnet_list_processes` 按精确可执行文件名查找进程及 PID；`mcpnet_process_control` 可加载拦截驱动、增删进程名称／PID 规则或清除规则，无需 UI 自动化。查找 PID 需要隐私读取权限；驱动和规则更改需要设置权限，加载驱动仍需 Windows 管理员权限。AI 也可用 `mcpnet_import_plugin` 导入 `main.go` 与 JSON（ZIP 或分开提供），再调用 `mcpnet_set_plugin_enabled`；插件会在本机运行。MCP 权限默认逐次询问，也可选择部分授权或完全允许；完全允许会略过所有确认，只连接可信客户端。URL 查询值、用户信息和片段会遮蔽，每段数据体最多 64 KiB。服务只绑定 `127.0.0.1`，本机其他程序仍可连接。`mcpnet_send_http_request` 可新建 HTTP/HTTPS 请求，`mcpnet_send_socket_request` 可新建 TCP/UDP 连接并传送 Base64 数据，`mcpnet_send_websocket_request` 可新建 ws/wss 连接并发送文本或二进制消息；网络发送和读取响应分别需要网络写入及隐私读取授权。已有 WebSocket/TCP/UDP 会话仍使用 `mcpnet_send_session_data`。

HTTP(S) 捕获可用 `mcpnet_replay_capture` 重发。AI 也可用 `mcpnet_send_http_request` 新建 HTTP/HTTPS 请求，或用 `mcpnet_send_socket_request` 建立 TCP/UDP 连接；发送和读取响应分别受网络写入及隐私读取权限控制。已有 WebSocket/TCP/UDP 会话使用 `mcpnet_send_session_data`。

### 版本与下载

| 版本 | 日期 | 状态 | 平台 | 成品下载 | 发布信息 |
|---|---|---|---|---|---|
| **v1.2.5** | 2026-11-04 | 修复进程捕获；插件 ZIP 导出、设置区单项展开动画及滚动条抖动修复 | Windows x64 | [下载 EXE](https://github.com/infycat/McpNet/releases/download/v1.2.5/McpNet-v1.2.5-windows-x64.exe) | [更新说明与校验码](https://github.com/infycat/McpNet/releases/tag/v1.2.5) |
| **v1.2.1** | 2026-10-24 | MCP 工具扩展、操作确认与隐私遮蔽 | Windows x64 | [下载 EXE](https://github.com/infycat/McpNet/releases/download/v1.2.1/McpNet-v1.2.1-windows-x64.exe) | [更新说明与校验码](https://github.com/infycat/McpNet/releases/tag/v1.2.1) |
| **v1.2.0** | 2026-10-23 | 大更新：开源插件平台、社区导入、Go hook 与自定义插件 UI | Windows x64 | [下载 EXE](https://github.com/infycat/McpNet/releases/download/v1.2.0/McpNet-v1.2.0-windows-x64.exe) | [更新说明与校验码](https://github.com/infycat/McpNet/releases/tag/v1.2.0) |
| **v1.1.4** | 2026-10-23 | 插件导入、Go hook 封包处理、自定义 HTML/JavaScript 界面 | Windows x64 | [下载 EXE](https://github.com/infycat/McpNet/releases/download/v1.1.4/McpNet-v1.1.4-windows-x64.exe) | [更新说明与校验码](https://github.com/infycat/McpNet/releases/tag/v1.1.4) |
| **v1.1.3** | 2026-10-23 | 完整修复已确认的 SunnyNet 旧导入路径启动崩溃 | Windows x64 | [下载 EXE](https://github.com/infycat/McpNet/releases/download/v1.1.3/McpNet-v1.1.3-windows-x64.exe) | [更新说明与校验码](https://github.com/infycat/McpNet/releases/tag/v1.1.3) |
| **v1.1.2** | 2026-10-23 | 启动修复；延后加载编辑器并修正超时误报 | Windows x64 | [下载 EXE](https://github.com/infycat/McpNet/releases/download/v1.1.2/McpNet-v1.1.2-windows-x64.exe) | [更新说明与校验码](https://github.com/infycat/McpNet/releases/tag/v1.1.2) |
| **v1.1.1** | 2026-10-20 | 修补版；整理源码入口、Discord 社群与作者页图片尺寸 | Windows x64 | [下载 EXE](https://github.com/infycat/McpNet/releases/download/v1.1.1/McpNet-v1.1.1-windows-x64.exe) | [更新说明与校验码](https://github.com/infycat/McpNet/releases/tag/v1.1.1) |
| **v1.1.0** | 2026-10-20 | 第二版；调整全屏设置窗口边界、补充功能截图 | Windows x64 | [下载 EXE](https://github.com/infycat/McpNet/releases/download/v1.1.0/McpNet-v1.1.0-windows-x64.exe) | [更新说明与校验码](https://github.com/infycat/McpNet/releases/tag/v1.1.0) |
| **v1.0.0** | 2026-10-20 | 首个正式版本；修复主题底板与全屏设置窗口、更新图标与作者页 | Windows x64 | [下载 EXE](https://github.com/infycat/McpNet/releases/download/v1.0.0/McpNet-v1.0.0-windows-x64.exe) | [更新说明与校验码](https://github.com/infycat/McpNet/releases/tag/v1.0.0) |

当前正式下载版本为 v1.2.5，旧版仍保留。v1.2.5 修复游戏进程 HTTP／WebSocket 流量未进入捕获，新增插件 ZIP 导出，统一新旧设置区单项展开动画，修复旧设置切换时的滚动条抖动，并改善表单和表格分隔线。进程拦截使用 WFP/NFAPI，加载驱动时启动仅绑定 127.0.0.1 的接收端，不会设置 Windows 系统代理或新增防火墙规则。v1.2.4 新增本机 RSA-2048 自签根 CA 自动生成与应用；私钥保存在用户配置目录，信任安装仍需用户明确操作。插件代码仍在本机运行，只启用可信来源。每次启动会在 `%LOCALAPPDATA%\McpNet_new\logs\` 写入带时间和 PID 的诊断日志，保留最近 50 份；无法写入时回退到用户配置目录或 `%TEMP%`。GitHub 自动生成的 Source code 压缩包是源码，不是应用程序。

v1.1.0 文件大小：91,961,856 bytes；SHA-256：`6939D6EB999FE8869E0C89B987FE22C5EBC01446874429746B8D03F57F2E93CD`。v1.0.0 SHA-256：`BFC3825775BCE65E29169A6DE613294BB3D5B987B12E7425EDD83FF1218C7630`。

### 安装、插件与安全

- Windows x64；需要 WebView2 Runtime，部分捕获场景也需要驱动、证书或系统设置。
- 启动应用不会自动开启全系统抓包；请在界面中自行启动监听，并按需单独设置系统代理。
- HTTPS 解密可能需要安装并信任本机 CA；证书固定等机制可能阻止解密。CA 设置可自动生成并应用本机 RSA-2048 自签根 CA；此操作不会自动安装到 Windows 受信任根证书存储区。仅分析你有权检查的设备与流量。
- 配置、WebView2 数据和用户插件位于 `%USERPROFILE%\McpNet_new\`。在“程序设置 → 插件功能 → 导入插件”可选择 ZIP 或文件夹；同一层需包含 `main.go` 和一个 JSON 清单（推荐 `plugin.json`）。文件选择由内置 WebView 处理，取消或导入错误不会关闭主程序。导入后默认停用，重复 ID 不覆盖。Go hooks 可自由组合协议、URL、字符串、正则或字节模式判断，并可改写响应后继续转发。插件 Go hook 可调用 `mcpnet.OpenWindow(title, html)` 建立内置工具窗口，或 `mcpnet.OpenExternalURL(url)` 打开外部 HTTP(S) 页面；窗口通过 `parent.postMessage` 触发 `OnPluginAction`，由 `mcpnet.Action()` 和 `mcpnet.Payload()` 读取动作和 JSON 字符串，并用 `mcpnet.SetUIResult()` 返回结果。客户端只提供通用窗口容器，不再为插件硬加专用“打开界面”按钮。内置窗口运行在限制网络和顶层导航的 sandbox iframe 中（HTML 上限 256 KiB、payload/result 各上限 16 KiB）；Go 插件代码本身仍在本机运行且不是安全沙箱，只导入并启用可信代码。
- 如果启动后没有出现窗口，请提供 `%LOCALAPPDATA%\McpNet_new\logs\` 中最新的 `McpNet_startup_*.log`；该目录不可写时会回退到用户配置目录，最后使用 `%TEMP%\McpNet_new\logs\`。
- 个人协议插件只保留在本机；GitHub 仓库仅包含 `plugins/examples/` 的通用示例，不发布个人插件、密钥、抓包或 EXE。

### 源码构建与目录

需要 Windows、Go 1.23+、Node.js/npm 和 WebView2 Runtime。`frontend/dist/` 与 `app.syso` 是构建输入。

```powershell
npm --prefix frontend ci
npm --prefix frontend run build
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

主要目录：`CommAnd/`（UI 命令）、`MapHash/`（请求辅助）、`Resource/`（脚本资源）、`frontend/src/`（Vue 源码）、`frontend/dist/`（嵌入前端）、`third_party/recovered-McpNet/`（本地核心依赖）、`build/`（Windows 资源）、`scripts/`（构建脚本）、`docs/`（扩展文档）、`plugins/examples/`（公开示例）。此仓库以 `deliverable/source/` 为根目录。本项目采用 MIT License；第三方组件仍适用各自许可，重新发布时请保留其许可声明。
