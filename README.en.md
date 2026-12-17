<h1><img src="build/appicon.png" width="48" height="48" align="absmiddle" alt=""> McpNet</h1>

> Windows desktop network analysis and protocol debugging tool with packet inspection, rules, plugins, and a local MCP service.

[繁體中文](README.md) · [简体中文](README.zh-CN.md) · **English**

[![Latest release](https://img.shields.io/github/v/release/infycat/McpNet?style=flat-square)](https://github.com/infycat/McpNet/releases) ![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue?style=flat-square) [![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

| Latest stable | Platform | Direct download | All versions |
|---|---|---|---|
| **v1.2.5** · Fixed process capture, plugin export, smooth settings transitions, and scroll jitter | Windows x64 | [Download McpNet-v1.2.5-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.2.5/McpNet-v1.2.5-windows-x64.exe) | [All releases](https://github.com/infycat/McpNet/releases) |

[v1.2.5 notes and SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.2.5)

> [!IMPORTANT]
> **Safety and disclaimer**
>
> - Use this tool only on devices and traffic you are authorized to analyze. Intercepting, decrypting, or modifying other people's traffic may be illegal or violate terms of service; consequences are yours.
> - Changing the system proxy, installing a local CA, or loading drivers affects this machine's network behavior; understand the impact first. The CA private key stays in your local settings folder — never share it.
> - Captures may contain accounts, tokens, and personal data; de-identify screenshots, plugins, and logs before sharing.
> - Go plugins run locally without a security sandbox; import and enable only trusted sources.
> - The MCP service binds only to `127.0.0.1:2026`, but other local programs can still connect; connect only trusted MCP clients and do not treat "allow all" as a default.
> - Provided "as is", without warranty. See [CHANGELOG.md](CHANGELOG.md) for version history.

## Requirements

| Use | Needs |
| --- | --- |
| Download | Windows x64, WebView2 Runtime; some capture scenarios also need drivers, certificates, or system settings, and loading drivers needs administrator rights |
| Build from source | Windows, Go 1.23+, Node.js/npm, WebView2 Runtime |

## Quick start

1. Download the latest EXE from the table above (not the Source code ZIP — that is source), and verify the SHA-256 on the Release page.
2. Run the EXE; if UAC appears, decide based on your environment.
3. Start capture yourself in the UI; launching the app does not start system-wide capture, and the system proxy is configured separately.
4. For HTTPS decryption, generate and apply the local root CA in CA settings, then decide yourself whether to install it into the Windows trusted root store.
5. To connect an AI client, enable MCP in settings, then add this to an MCP client that supports Streamable HTTP:

```json
{
  "mcpServers": {
    "mcpnet": {
      "url": "http://127.0.0.1:2026/mcp"
    }
  }
}
```

Health check: `http://127.0.0.1:2026/health`. MCP permissions ask per operation by default; see "Protocols and conditions" below.

McpNet is an open-source, extensible Windows network analysis tool built with a Go/Wails backend, Vue 3 UI, and the McpNet core. Alongside HTTP(S), WebSocket, TCP, and UDP analysis, rules, and local MCP, users can build Go plugins for protocol decoding, packet conditions, data modification, and small custom tools—without waiting for every capability to be built into the core. Launching the app does **not** enable system-wide interception; capture and system-proxy controls are separate.

### App icon

The refreshed square icon uses a transparent background and integrates the “Net” lettering with packet paths and MCP connection nodes. A cyan-to-mint gradient, white connector rings, yellow signal accents, and a dark outline make both network capture and MCP immediately recognizable. `build/appicon.png` is the preview source; the Windows/Wails `.ico` resources use the same artwork.

| Area | Capabilities |
|---|---|
| Traffic analysis | HTTP/HTTPS requests and responses, WebSocket messages, TCP/UDP connections and payloads |
| Rules | Hosts, forwarding/replacement, request/response processing, certificates, and scripts |
| Open plugin platform | Community ZIP/folder imports, flexible Go hooks and packet processing, custom HTML/JavaScript plugin windows |
| MCP | Local HTTP MCP, status, capture controls, system proxy, and UI-command tools |
| Desktop | Windows, Wails v2, Vue 3, WebView2; Traditional Chinese, Simplified Chinese, and English |

### Architecture and flow

```mermaid
flowchart LR
  UI[Vue 3 UI] <-->|Wails bindings and events| APP[Go application]
  APP --> RULE[Rules and config]
  APP --> PLUG[Yaegi plugin hooks]
  APP --> MCP[Local MCP HTTP service]
  APP --> CORE[McpNet core]
  CORE <--> NET[Windows driver or proxy path]
  NET <--> TARGET[Target app and network]
  MCP <--> CLIENT[Local MCP client]
  CORE --> EVENT[HTTP / HTTPS / WS / TCP / UDP events]
  EVENT --> APP
```

```mermaid
flowchart TD
  A[User starts capture] --> B[Proxy or driver receives traffic] --> C{Protocol}
  C -->|HTTP / HTTPS| D[Request, response, and rules]
  C -->|WebSocket| E[Message events and plugin hooks]
  C -->|TCP / UDP| F[Connection and data events]
  D --> G[Enabled rules and plugins]
  E --> G
  F --> G
  G --> H[Inspect, modify, or forward] --> I[Peer / client]
```

### Feature screenshots

These product screenshots demonstrate the main features: process interception and nearby-process discovery, application settings, the multi-color theme gallery, local Go plugin editing, and MCP service configuration.

**Process interception and nearby-process list**

<img src="docs/screenshots/process-interception.png" width="900" alt="Process interception settings and selectable process list" />

**Application settings and language selection**

<img src="docs/screenshots/settings-overview.png" width="900" alt="Application settings overview with Traditional Chinese selected" />

**Multi-color themes**

<img src="docs/screenshots/theme-gallery.png" width="900" alt="Dark, light, and gradient interface theme selection" />

**Local Go plugin editor**

<img src="docs/screenshots/plugin-editor.png" width="900" alt="Plugin code editor and McpNet hook API reference" />

**Local MCP service settings**

<img src="docs/screenshots/mcp-settings.png" width="900" alt="Local MCP service status, endpoint, and client configuration JSON" />

### Open plugin ecosystem: build your own features

McpNet is not limited to built-in decoders. Its core, UI, and plugin examples are open source so users and community authors can build and share plugins around their own protocols and workflows. This open extension model lets the community keep adding capabilities without waiting for every packet format to become a built-in feature.

- **Easy sharing:** Import a ZIP or folder containing `main.go` and one JSON manifest. Imported plugins are disabled by default so unfamiliar code never runs immediately.
- **Flexible matching:** Go hooks can inspect HTTP requests/responses, WebSocket, UDP, and other events using protocol, direction, URL, text, regexp, byte patterns, or arbitrary custom logic.
- **Custom processing:** Decode or encode data, modify matching packets, and return them to the existing forwarding flow. The plugin author defines when and how it runs.
- **Custom UI:** An optional HTML/JavaScript window can exchange inputs and results with Go plugin logic through plugin actions.
- **Safety and boundaries:** Go plugins run locally without a security sandbox; import trusted code only. Personal plugins, keys, and captures stay local; the repository publishes generic examples only.

See [`plugins/examples/README.md`](plugins/examples/README.md) for package format, hook examples, and the UI API.

### Mind map

```mermaid
mindmap
  root((McpNet))
    Desktop app
      Wails v2
      Go backend
      Vue 3 UI
      WebView2
    Traffic analysis
      HTTP / HTTPS
      WebSocket
      TCP
      UDP
      Windows driver and proxy
    Extensions
      Rules and scripts
      Yaegi Go plugins
      Personal plugins stay local
      Public sample plugins
    Integration
      Local HTTP MCP
      JSON-RPC tools
      Status and capture controls
    Delivery
      GitHub Releases
      Windows x64 executable
      Versions and checksums
      Three-language docs
```

### Protocols and conditions

| Protocol / interface | Capability | Conditions and limitations |
|---|---|---|
| HTTP | Request/response inspection, rules, hooks, body editing | Traffic must traverse an enabled capture path |
| HTTPS / TLS | TLS/HTTPS handling and certificate management | Decryption depends on CA trust, pinning, and app behavior |
| WebSocket | Connection/message inspection, hooks, codec processing | Depends on proxy path and enabled rules/plugins |
| TCP | Connection/data events, forwarding, and scripts | Depends on Windows driver or proxy configuration |
| UDP | Send/receive events and plugin hooks | Capture may require a driver, process setup, or proxy |
| MCP | JSON-RPC, tools, SSE, health check | Bound to `127.0.0.1:2026` by default |

MCP endpoints: `http://127.0.0.1:2026/mcp` and `/health`. Tools expose capture metadata/details, plugin listing/import/enabling, status, listener/proxy control, existing-session WebSocket/TCP/UDP sends, direct HTTP/HTTPS/WebSocket/TCP/UDP requests, process lookup/interception controls, and UI-backed commands. `mcpnet_list_commands` discovers UI/backend commands; AI clients can invoke them with `mcpnet_command` using the same `Args` object as the UI; each command lists its `argument_fields`. Commands are assigned to private-read, settings, plugin-code, or network-write permission categories; unknown commands require per-call confirmation. Changing MCP permissions always requires direct user confirmation. MCP file-picker commands accept an absolute Args.Path without opening native dialogs or reading/writing the selected file; default CA export accepts an absolute .cer path and refuses to overwrite; commands that require administrator privileges still depend on OS authorization. `mcpnet_list_processes` finds local processes by exact executable name and returns PIDs; `mcpnet_process_control` can load the interception driver, add/remove process-name or PID filters, or clear filters without UI automation. PID lookup requires private-read permission; driver/filter operations require settings permission, and loading the driver still requires Windows administrator privileges. MCP permissions default to asking per operation; users may instead grant selected categories or unrestricted access. Unrestricted access skips all confirmations, so connect trusted clients only. URL query values, user info, and fragments are redacted, and each body is capped at 64 KiB. The service binds only to `127.0.0.1`, but other local processes can connect. `mcpnet_send_http_request` creates direct HTTP/HTTPS requests and `mcpnet_send_socket_request` opens TCP/UDP connections for arbitrary Base64 payloads, while `mcpnet_send_websocket_request` opens ws/wss connections and sends text or binary messages. Each send requires network-write authorization; response headers/body require separate private-read authorization. Existing WebSocket/TCP/UDP sessions use `mcpnet_send_session_data`.

HTTP(S) captures can be replayed with `mcpnet_replay_capture`. AI clients can also make direct HTTP/HTTPS requests with `mcpnet_send_http_request` or open TCP/UDP connections with `mcpnet_send_socket_request` or new WebSocket sessions with `mcpnet_send_websocket_request`; network writes and response reads have separate permission categories. Existing WebSocket/TCP/UDP sessions use `mcpnet_send_session_data`.

### Versions and downloads

| Version | Date | Status | Platform | Download | Release info |
|---|---|---|---|---|---|
| **v1.2.5** | 2026-11-04 | Fixed process capture; added plugin ZIP export, animated single-open settings, and a fix for scroll jitter | Windows x64 | [Download EXE](https://github.com/infycat/McpNet/releases/download/v1.2.5/McpNet-v1.2.5-windows-x64.exe) | [Notes and checksum](https://github.com/infycat/McpNet/releases/tag/v1.2.5) |
| **v1.2.1** | 2026-10-24 | Expanded MCP tools with per-action approval and privacy protections | Windows x64 | [Download EXE](https://github.com/infycat/McpNet/releases/download/v1.2.1/McpNet-v1.2.1-windows-x64.exe) | [Notes and checksum](https://github.com/infycat/McpNet/releases/tag/v1.2.1) |
| **v1.2.0** | 2026-10-23 | Major update: open plugin platform, community imports, Go hooks, and custom plugin UI | Windows x64 | [Download EXE](https://github.com/infycat/McpNet/releases/download/v1.2.0/McpNet-v1.2.0-windows-x64.exe) | [Notes and checksum](https://github.com/infycat/McpNet/releases/tag/v1.2.0) |
| **v1.1.4** | 2026-10-23 | Plugin imports, flexible Go hooks, and custom HTML/JavaScript UI | Windows x64 | [Download EXE](https://github.com/infycat/McpNet/releases/download/v1.1.4/McpNet-v1.1.4-windows-x64.exe) | [Notes and checksum](https://github.com/infycat/McpNet/releases/tag/v1.1.4) |
| **v1.1.3** | 2026-10-23 | Fully fixes confirmed startup crash from legacy SunnyNet imports | Windows x64 | [Download EXE](https://github.com/infycat/McpNet/releases/download/v1.1.3/McpNet-v1.1.3-windows-x64.exe) | [Notes and checksum](https://github.com/infycat/McpNet/releases/tag/v1.1.3) |
| **v1.1.2** | 2026-10-23 | Startup compatibility fix; restore editor initialization and improve diagnostics | Windows x64 | [Download EXE](https://github.com/infycat/McpNet/releases/download/v1.1.2/McpNet-v1.1.2-windows-x64.exe) | [Notes and checksum](https://github.com/infycat/McpNet/releases/tag/v1.1.2) |
| **v1.1.1** | 2026-10-20 | Patch; consolidated source links, Discord community, smaller author image | Windows x64 | [Download EXE](https://github.com/infycat/McpNet/releases/download/v1.1.1/McpNet-v1.1.1-windows-x64.exe) | [Notes and checksum](https://github.com/infycat/McpNet/releases/tag/v1.1.1) |
| **v1.1.0** | 2026-10-20 | Second release; maximized settings bounds fixed and feature screenshots added | Windows x64 | [Download EXE](https://github.com/infycat/McpNet/releases/download/v1.1.0/McpNet-v1.1.0-windows-x64.exe) | [Notes and checksum](https://github.com/infycat/McpNet/releases/tag/v1.1.0) |
| **v1.0.0** | 2026-10-20 | Initial stable release; themed panels, maximized settings, icon, and author page updated | Windows x64 | [Download EXE](https://github.com/infycat/McpNet/releases/download/v1.0.0/McpNet-v1.0.0-windows-x64.exe) | [Notes and checksum](https://github.com/infycat/McpNet/releases/tag/v1.0.0) |

The current official download is v1.2.5, with older releases retained as history. The latest build fixes game-process HTTP/WebSocket capture, adds plugin ZIP export, and uses smooth single-open settings transitions and fixes scroll jitter by targeting the active settings header once after transitions finish; field/table borders are clearer. Process interception uses WFP/NFAPI and starts a receiver bound only to 127.0.0.1 when the driver loads. It does not configure the Windows system proxy or add a firewall rule. v1.2.4 added local RSA-2048 self-signed root CA generation and application; the private key stays in the user configuration directory, and Windows trust installation remains an explicit user action. Plugin code runs locally; enable trusted code only. Each launch writes a timestamped diagnostic log under `%LOCALAPPDATA%\McpNet_new\logs\` (with config-directory and `%TEMP%` fallbacks); the newest 50 are retained. Publishing a GitHub Release triggers GitHub Actions to build and upload the Windows x64 executable and add its file size and SHA-256. GitHub's automatically generated source archives are not executable builds.

v1.1.0 file size: 91,961,856 bytes; SHA-256: `6939D6EB999FE8869E0C89B987FE22C5EBC01446874429746B8D03F57F2E93CD`. v1.0.0 SHA-256: `BFC3825775BCE65E29169A6DE613294BB3D5B987B12E7425EDD83FF1218C7630`.

### Setup, plugins, and safety

- Windows x64; WebView2 Runtime is required. Release builds embed Microsoft's small Evergreen bootstrapper and can offer to install a missing runtime; the runtime download still requires internet. Some capture scenarios also need drivers, certificates, or OS configuration.
- Launching the app does not enable system-wide capture. Start capture in the UI and configure the system proxy separately as needed.
- HTTPS decryption may require trusting a local CA; certificate pinning may prevent decryption. CA settings can generate and apply a local RSA-2048 self-signed root CA, but this does not automatically install it in the Windows trusted root store. Use only with devices and traffic you are authorized to inspect.
- User settings and plugins live under `%USERPROFILE%\McpNet_new\`; the WebView2 profile uses `%LOCALAPPDATA%\McpNet_new\WebView2` when available and falls back to other writable locations. In **Program Settings → Plugin Features → Import plugin**, select a ZIP or folder containing `main.go` and one JSON manifest (`plugin.json` recommended) at the same level. The embedded WebView handles selection so cancelling or an import error does not close the app. Imports are disabled by default and duplicate IDs are not overwritten. Go hooks can combine protocol, URL, string, regexp, and byte-pattern checks across HTTP request/response, WebSocket, UDP, and other events, then rewrite responses before forwarding. Go hook code can call `mcpnet.OpenWindow(title, html)` for an in-app tool window or `mcpnet.OpenExternalURL(url)` for an external HTTP(S) page. The generic client window hosts plugin HTML in a sandboxed iframe; `parent.postMessage` dispatches to `OnPluginAction`, with `mcpnet.Action()` and `mcpnet.Payload()` exposing the action and JSON string; `mcpnet.SetUIResult()` sends a result back. Network and top-level navigation are blocked (256 KiB HTML and 16 KiB payload/result limits). The client does not add a plugin-specific “Open UI” button. Go plugin code itself runs locally without a security sandbox; import and enable trusted code only.
- If the window does not appear at startup, provide the newest `McpNet_startup_*.log` from `%LOCALAPPDATA%\McpNet_new\logs\`. If that location is not writable, the app falls back to the user config directory and then `%TEMP%\McpNet_new\logs\`.
- Personal protocol plugins remain on the developer's machine. The GitHub repository contains only generic `plugins/examples/`; personal plugins, keys, captures, and the built EXE are not committed.

### Build from source and layout

Requirements: Windows, Go 1.23+, Node.js/npm, and WebView2 Runtime. `frontend/dist/` and `app.syso` are build inputs.

```powershell
npm --prefix frontend ci
npm --prefix frontend run build
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

Key paths: `CommAnd/` (UI commands), `MapHash/` (request helpers), `Resource/` (script resources), `frontend/src/` (Vue source), `frontend/dist/` (embedded frontend), `third_party/recovered-McpNet/` (local core dependency), `build/` (Windows resources), `scripts/` (build scripts), `docs/` (extended docs), and `plugins/examples/` (public samples). The repository root is `deliverable/source/`. This project uses the MIT License; third-party components retain their own license terms, which must be preserved when redistributing.
