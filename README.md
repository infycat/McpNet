# McpNet

<p align="center"><img src="build/appicon.png" width="176" alt="McpNet icon combining Net lettering, packet paths, and MCP connection nodes" /></p>

> Windows 桌面網路分析與協定除錯工具，整合封包檢視、規則處理、插件擴充與本機 MCP 服務。

**繁體中文** · [简体中文](README.zh-CN.md) · [English](README.en.md)

[![Latest release](https://img.shields.io/github/v/release/infycat/McpNet?style=flat-square)](https://github.com/infycat/McpNet/releases) ![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue?style=flat-square) [![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

| 最新穩定版 | 平台 | 直接下載 | 全部版本 |
|---|---|---|---|
| **v1.2.5** · 修復進程捕獲、插件匯出、設定展開動畫與捲動條震動 | Windows x64 | [下載 McpNet-v1.2.5-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.2.5/McpNet-v1.2.5-windows-x64.exe) | [全部版本](https://github.com/infycat/McpNet/releases) |

[v1.2.5 更新內容與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.2.5)

下載成品請使用上表的 EXE 連結；GitHub 頁面上的 **Source code ZIP/TAR.GZ 是原始碼，不是安裝程式**。首次使用前請先閱讀下方的安全與免責聲明。

> [!IMPORTANT]
> **安全與免責聲明**
>
> - 只在你有權分析的裝置與流量上使用本工具。攔截、解密或修改他人流量可能違法或違反服務條款，後果由使用者自負。
> - 修改系統代理、安裝本機 CA、載入驅動都會影響本機網路行為；理解影響後才操作。CA 私鑰留在本機設定目錄，切勿分享。
> - 抓包內容可能包含帳號、token 與個人資料；分享截圖、插件或日誌前先去識別化。
> - Go 插件在本機執行且沒有安全沙箱隔離，只匯入並啟用可信來源。
> - MCP 服務只綁定 `127.0.0.1:2026`，但本機其他程式也可能連線；只連接信任的 MCP 客戶端，不要把「完全允許」當預設。
> - 本專案按「現況」提供，不附任何保證。版本歷史見 [CHANGELOG.md](CHANGELOG.md)。

## 系統需求

| 用途 | 需要 |
| --- | --- |
| 下載成品 | Windows x64、WebView2 Runtime；部分攔截情境另需驅動、憑證或系統設定，載入驅動需管理員權限 |
| 從原始碼建置 | Windows、Go 1.23+、Node.js/npm、WebView2 Runtime |

## 快速開始

1. 從上方表格下載最新版 EXE（不要下載 Source code ZIP，那是原始碼），並核對 Release 頁的 SHA-256。
2. 執行 EXE；若出現 UAC，依你的環境判斷是否授權。
3. 在介面中自行啟動監聽；開啟程式不會自動開始全系統抓包，系統代理需另外設定。
4. 如需 HTTPS 解密，在 CA 設定產生並套用本機根 CA，再自行決定是否安裝至 Windows 受信任根憑證存放區。
5. 如需讓 AI 客戶端連接，在程式設定啟用 MCP 後，把以下設定加入支援 Streamable HTTP 的 MCP 客戶端：

```json
{
  "mcpServers": {
    "mcpnet": {
      "url": "http://127.0.0.1:2026/mcp"
    }
  }
}
```

健康檢查：`http://127.0.0.1:2026/health`。MCP 權限預設逐次詢問，詳見下方「支援協定與 MCP」。

## 專案簡介

McpNet 是以開源與可擴充為核心的 Windows 網路分析工具，由 Go/Wails 桌面後端、Vue 3 介面與 McpNet 網路核心組成。除了 HTTP(S)、WebSocket、TCP、UDP 流量分析、規則和本機 MCP，使用者也能透過 Go 插件自行打造協定解碼、封包條件、資料修改和小型工具介面，不必等待核心內建每一項功能。程式啟動不會自動開始全系統攔截：流量監聽與系統代理由使用者分別控制。

### 品牌圖示

新版採用方形透明底圖示，將「Net」字樣直接融入封包路徑與 MCP 連接節點；青綠漸層為主色，搭配白色連接點、黃色訊號段與深色描邊，讓網路抓包與 MCP 元素更清晰易辨。`build/appicon.png` 是預覽來源，Windows/Wails 使用的 `.ico` 資源同步更新為同一設計。

| 類別 | 功能 |
|---|---|
| 流量分析 | HTTP/HTTPS 請求與回應、WebSocket 訊息、TCP/UDP 連線與資料檢視 |
| 規則與處理 | Hosts、轉送／替換、請求與回應處理、憑證及腳本設定 |
| 開源插件平台 | 社群 ZIP／資料夾匯入、Go hook 自訂判斷與封包處理、HTML/JavaScript 插件小視窗 |
| MCP 整合 | 本機 HTTP MCP、狀態查詢、監聽控制、系統代理及 UI 命令工具 |
| 桌面介面 | Windows、Wails v2、Vue 3、WebView2；繁體中文、簡體中文與英文 |

## 架構與資料流程

```mermaid
flowchart LR
  UI[Vue 3 介面] <-->|Wails 綁定與事件| APP[Go 應用]
  APP --> RULE[規則與設定]
  APP --> PLUG[Yaegi 插件 hook]
  APP --> MCP[本機 MCP HTTP 服務]
  APP --> CORE[McpNet 核心]
  CORE <--> NET[Windows 驅動或代理路徑]
  NET <--> TARGET[目標應用與網路]
  MCP <--> CLIENT[本機 MCP 客戶端]
  CORE --> EVENT[HTTP / HTTPS / WS / TCP / UDP 事件]
  EVENT --> APP
```

### 封包處理流程

```mermaid
flowchart TD
  A[使用者啟動監聽] --> B[代理或驅動取得流量]
  B --> C{協定辨識}
  C -->|HTTP / HTTPS| D[請求、回應與規則處理]
  C -->|WebSocket| E[訊息事件與插件 hook]
  C -->|TCP / UDP| F[連線與資料事件]
  D --> G[啟用的規則與插件]
  E --> G
  F --> G
  G --> H[檢視、修改或轉送]
  H --> I[目標端／用戶端]
```

### 功能截圖

以下產品截圖用來直觀展示主要功能：進程攔截與附近應用清單、程式設定、多色系主題、本機 Go 插件編輯，以及 MCP 服務設定。

**進程攔截與附近應用清單**

<img src="docs/screenshots/process-interception.png" width="900" alt="進程攔截設定與可選擇的進程清單" />

**程式設定與語言選擇**

<img src="docs/screenshots/settings-overview.png" width="900" alt="程式設定總覽及繁體中文語言選項" />

**多色系主題**

<img src="docs/screenshots/theme-gallery.png" width="900" alt="深色、淺色與漸層介面主題選擇" />

**本機 Go 插件編輯器**

<img src="docs/screenshots/plugin-editor.png" width="900" alt="插件程式碼編輯器與 McpNet hook API 說明" />

**本機 MCP 服務設定**

<img src="docs/screenshots/mcp-settings.png" width="900" alt="本機 MCP 服務狀態、端點與客戶端設定 JSON" />

### 開源插件生態：自己動手擴充功能

McpNet 不把功能限制在內建解碼器：核心、介面和插件範例以開源方式提供，讓使用者與社群作者能自行開發、分享插件，按自己的協定和工作流程組裝工具。這種開放式插件模式讓社群可以持續補充功能，而不必為每種封包格式等待主程式改版。

- **快速分享：** 插件可由 ZIP 或資料夾一鍵匯入，套件包含 `main.go` 和一個 JSON 清單；匯入後預設停用，避免來源不明的程式碼直接執行。
- **自由判斷：** Go hook 可依協定、方向、URL、字串、正則、位元組模式或任意自訂條件檢查 HTTP 請求／回應、WebSocket、UDP 等資料。
- **按需處理：** 插件可解碼或編碼資料、修改符合條件的封包，再交回既有流程轉送；使用者以 Go 邏輯定義觸發條件和處理方式。
- **自訂介面：** 清單可選擇提供 HTML/JavaScript 小視窗，透過插件 action 與 Go 邏輯交換參數和結果，製作專屬操作面板。
- **安全與邊界：** Go 插件在本機執行，沒有安全沙箱隔離，只匯入可信來源；個人插件、密鑰和抓包資料留在本機，倉庫只放通用公開範例。

詳細套件格式、hook 範例與 UI API 請參閱 [`plugins/examples/README.md`](plugins/examples/README.md)。

### 腦圖

```mermaid
mindmap
  root((McpNet))
    桌面應用
      Wails v2
      Go 後端
      Vue 3 介面
      WebView2
    流量分析
      HTTP / HTTPS
      WebSocket
      TCP
      UDP
      Windows 驅動與代理
    擴充
      規則與腳本
      Yaegi Go 插件
      個人插件留在本機
      公開範例插件
    整合
      本機 HTTP MCP
      JSON-RPC 工具
      狀態與監聽控制
    發布
      GitHub Releases
      Windows x64 成品
      版本與校驗碼
      三語文件
```

### 專案分佈與發布

```mermaid
flowchart TB
  subgraph REPO[GitHub 原始碼倉庫]
    GO[Go / Wails 原始碼]
    FE[frontend/src 與 frontend/dist]
    CORE[third_party/recovered-McpNet]
    DOC[README、文件與建置腳本]
    EX[plugins/examples 公開範例]
  end
  GO -->|建置時嵌入| FE
  GO -->|本機 replace 依賴| CORE
  GO --> BUILD[Windows 建置]
  BUILD -->|上傳版本成品| RELEASE[GitHub Release]
  RELEASE --> USER[使用者下載 EXE]
  LOCAL[使用者本機插件與設定] -->|啟動時載入| GO
  GO -->|127.0.0.1:2026| MCPCLIENT[MCP 客戶端]
```

## 支援協定與 MCP

| 協定／介面 | 支援功能 | 條件與限制 |
|---|---|---|
| HTTP | 請求／回應檢視、規則處理、插件 hook、內容編輯 | 流量須經過已啟用的監聽路徑 |
| HTTPS / TLS | TLS/HTTPS 處理、憑證管理 | 解密取決於 CA 信任、憑證釘選及應用程式行為 |
| WebSocket | 連線與訊息檢視、訊息 hook、編解碼處理 | 取決於代理路徑及啟用的規則／插件 |
| TCP | 連線與資料事件、轉送及腳本處理 | 取決於 Windows 驅動或代理設定 |
| UDP | 收送事件與插件 hook | 擷取可能需要驅動、程序設定或代理 |
| MCP | JSON-RPC、工具呼叫、SSE、健康檢查 | 預設僅綁定 `127.0.0.1:2026` |

MCP 端點：`http://127.0.0.1:2026/mcp`；健康檢查：`http://127.0.0.1:2026/health`。支援 `initialize`、`ping`、`tools/list`、`tools/call`，提供封包清單／詳情、插件清單／導入／啟用，以及狀態、監聽、代理、既有連線發送、新建 HTTP/HTTPS、WebSocket、TCP/UDP 請求、進程查找與進程攔截控制。`mcpnet_list_commands` 可列出 UI／後端命令，AI 可再用 `mcpnet_command` 執行命令並傳入與介面相同的 `Args`；命令目錄會提供各操作的 `argument_fields`、`permission_category` 與 `authorization`，方便 AI 準備正確鍵值並了解授權方式；依 `Type` 變化的右鍵選單操作也會標示為情境權限。這些命令依私密資料、設定、插件程式碼或網路寫入權限分類，未知命令逐次詢問。修改 MCP 權限本身一律需要使用者直接確認。MCP 的選檔／存檔命令可傳入絕對 Args.Path，不會開啟原生視窗，也不讀寫該檔案；默認 CA 證書匯出可指定 .cer 絕對路徑且不覆寫既有檔案；需要管理員權限的操作仍由 Windows 權限控制。`mcpnet_list_processes` 依精確執行檔名稱列出匹配的進程及 PID；`mcpnet_process_control` 可載入攔截驅動、增刪進程名稱／PID 規則或清除規則，無需 UI 自動化。查找 PID 需要私密資料權限；驅動與規則變更需要設定權限，驅動載入仍需 Windows 管理員權限。AI 亦可透過 `mcpnet_import_plugin` 導入 `main.go` 與 JSON（ZIP 或分開提供），再以 `mcpnet_set_plugin_enabled` 啟用；Go 插件會在本機執行。MCP 權限預設逐次詢問，也可在程式設定中選擇部分授權或完全允許；完全允許會略過所有操作確認，請只連接信任的 MCP 客戶端。URL 查詢值、使用者資訊與片段預設遮蔽，每段本文最多 64 KiB。服務只綁定 `127.0.0.1`，但本機其他程式也可能連線。`mcpnet_send_http_request` 可直接建立 HTTP/HTTPS 請求，`mcpnet_send_socket_request` 可建立 TCP/UDP 連線並傳送任意 Base64 資料，`mcpnet_send_websocket_request` 可新建 ws/wss 連線並傳送文字或二進位訊息；每次都需網路發送授權，回應標頭／本文須另經私密資料授權。既有 WebSocket/TCP/UDP 會話仍使用 `mcpnet_send_session_data`。

HTTP(S) 捕獲可使用 `mcpnet_replay_capture` 重播到原始目標。AI 也可用 `mcpnet_send_http_request` 發送新 HTTP/HTTPS 請求，或用 `mcpnet_send_socket_request` 建立 TCP/UDP 連線；新連線發送需要網路發送授權，讀取回應需要私密資料授權。WebSocket/TCP/UDP 既有連線使用 `mcpnet_send_session_data`。

AI 也可透過 `mcpnet_get_plugin` 讀取插件清單與（經私密資料授權後）原始碼，使用 `mcpnet_save_plugin` 建立／更新插件，使用 `mcpnet_plugin_ui_action` 呼叫插件的 `OnPluginAction`，或使用 `mcpnet_delete_plugin` 刪除插件。保存的插件必須保持停用，再另行呼叫 `mcpnet_set_plugin_enabled` 並授權後才會執行。這些插件 MCP 工具直接呼叫 Go 後端，不需要模擬操作介面；Go 插件沒有沙箱隔離，只應使用可信任程式碼。

## 版本與下載

目前正式下載版本為 v1.2.5；舊版仍保留。v1.2.5 修復遊戲進程 HTTP／WebSocket 流量未進入捕獲，新增插件 ZIP 匯出，統一新舊設定區一次只展開一項，並讓新版區塊沿用舊區塊的平滑展開動畫；同時修復舊設定切換時捲動條震動，改用實際標題位置並只在需要時校正一次，並改善表單及表格分隔線。進程攔截使用 WFP/NFAPI，載入驅動時啟動僅綁定 127.0.0.1 的接收端，不會設定 Windows 系統代理或新增防火牆規則。v1.2.4 新增本機 RSA-2048 自簽根 CA 自動產生與套用；私鑰留在使用者設定目錄，信任安裝仍需使用者明確操作。每次啟動日誌位於 `%LOCALAPPDATA%\McpNet_new\logs\McpNet_startup_*.log`，最近 50 份會保留。GitHub 自動產生的原始碼壓縮檔不是可執行成品。

| 版本 | 日期 | 狀態 | 平台 | 成品下載 | 發布資訊 |
|---|---|---|---|---|---|
| **v1.2.5** | 2026-11-04 | 修復進程捕獲；插件 ZIP 匯出；設定動畫與捲動條震動修正 | Windows x64 | [McpNet-v1.2.5-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.2.5/McpNet-v1.2.5-windows-x64.exe) | [更新說明與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.2.5) |
| **v1.2.1** | 2026-10-24 | MCP 工具擴充、操作確認與隱私遮蔽 | Windows x64 | [McpNet-v1.2.1-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.2.1/McpNet-v1.2.1-windows-x64.exe) | [更新說明與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.2.1) |
| **v1.2.0** | 2026-10-23 | 大更新：開源插件平台、社群匯入、Go hook 與自訂插件 UI | Windows x64 | [McpNet-v1.2.0-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.2.0/McpNet-v1.2.0-windows-x64.exe) | [更新說明與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.2.0) |
| **v1.1.4** | 2026-10-23 | 插件匯入、Go hook 封包處理、自訂 HTML/JavaScript 介面 | Windows x64 | [McpNet-v1.1.4-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.1.4/McpNet-v1.1.4-windows-x64.exe) | [更新說明與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.1.4) |
| **v1.1.3** | 2026-10-23 | 完整修正已確認的 SunnyNet 舊匯入路徑啟動崩潰 | Windows x64 | [McpNet-v1.1.3-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.1.3/McpNet-v1.1.3-windows-x64.exe) | [更新說明與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.1.3) |
| **v1.1.2** | 2026-10-23 | 啟動相容性修正；恢復穩定編輯器初始化並補強日誌 | Windows x64 | [McpNet-v1.1.2-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.1.2/McpNet-v1.1.2-windows-x64.exe) | [更新說明與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.1.2) |
| **v1.1.1** | 2026-10-20 | 修補版；整理源碼入口、Discord 社群與作者頁圖片尺寸 | Windows x64 | [McpNet-v1.1.1-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.1.1/McpNet-v1.1.1-windows-x64.exe) | [更新說明與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.1.1) |
| **v1.1.0** | 2026-10-20 | 第二版；調整全屏設定視窗上下邊界、補充功能截圖 | Windows x64 | [McpNet-v1.1.0-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.1.0/McpNet-v1.1.0-windows-x64.exe) | [更新說明與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.1.0) |
| **v1.0.0** | 2026-10-20 | 首個正式版本；主題底板、全屏設定視窗、圖示與作者頁更新 | Windows x64 | [McpNet-v1.0.0-windows-x64.exe](https://github.com/infycat/McpNet/releases/download/v1.0.0/McpNet-v1.0.0-windows-x64.exe) | [更新說明與 SHA-256](https://github.com/infycat/McpNet/releases/tag/v1.0.0) |

v1.1.2 回復至已驗證可啟動的 v1.1.1 編輯器初始化順序，移除可能將重複啟動轉送至隱藏程序的行為，並把 30 秒逾時改為持續記錄進度。每次啟動會在 `%LOCALAPPDATA%\McpNet_new\logs\` 建立帶時間與 PID 的日誌，保留最近 50 份；若無法寫入則回退至使用者設定目錄或 `%TEMP%`。每次發布 GitHub Release 後，GitHub Actions 會自動建置 Windows x64 EXE、上傳成品並補上檔案大小與 SHA-256。v1.1.1 的源碼入口、Discord 社群與作者頁更新詳見其 Release。

v1.1.0 成品大小：91,961,856 bytes；SHA-256：`6939D6EB999FE8869E0C89B987FE22C5EBC01446874429746B8D03F57F2E93CD`。v1.0.0 SHA-256：`BFC3825775BCE65E29169A6DE613294BB3D5B987B12E7425EDD83FF1218C7630`。v1.1.2 的檔案資訊會在自動建置完成後顯示於 Release。

## 安裝與使用

- **平台：** Windows x64。需要 WebView2 Runtime；部分流量攔截情境也需要相應驅動、憑證或系統設定。
- **啟動：** 下載 EXE 後執行。若 Windows 顯示 UAC，請依自己的環境判斷是否授權。
- **監聽：** 開啟程式不等於開始全系統抓包；在介面中自行啟動監聽，並按需要分別設定系統代理。
- **HTTPS：** 解密可能需要安裝並信任本機 CA；憑證釘選等應用程式保護可能阻止解密。CA 設定可自動產生並套用本機 RSA-2048 自簽根 CA；此操作不會自動安裝至 Windows 受信任根憑證存放區。
- **資料位置：** 設定、WebView2 資料及插件位於 `%USERPROFILE%\McpNet_new\`。
- **啟動診斷：** 若視窗未出現，請提供 `%LOCALAPPDATA%\McpNet_new\logs\` 中最新的 `McpNet_startup_*.log`；若該位置不可寫，程式會回退至使用者設定目錄，再使用 `%TEMP%\McpNet_new\logs\`。

只在你有權分析的裝置及流量上使用本工具。修改系統代理或安裝 CA 會影響本機網路行為，使用前請理解其影響。

## 插件與公開內容邊界

執行時從 `%USERPROFILE%\McpNet_new\plugins\<plugin-id>\` 載入使用者插件。在「程序設定 → 插件功能 → 導入插件」可選擇 ZIP 或資料夾；套件須在同一層包含 `main.go` 和一個 JSON 清單（建議命名 `plugin.json`）。檔案選擇由內置 WebView 處理，取消或匯入錯誤不會關閉主程式；匯入後預設停用，重複 ID 不會覆蓋既有插件。Go hooks 可自由組合協議、URL、字串、正則與位元組模式判斷，並可修改回應後繼續轉送。插件程式可在 Go hook 中呼叫 `mcpnet.OpenWindow(title, html)` 建立內置工具窗口，或 `mcpnet.OpenExternalURL(url)` 開啟外部 HTTP(S) 頁面；內置窗口透過 `parent.postMessage` 觸發 `OnPluginAction`，由 `mcpnet.Action()` 與 `mcpnet.Payload()` 讀取動作和 JSON 字串，並可用 `mcpnet.SetUIResult()` 回傳結果。客戶端只提供通用窗口容器，不會為每個插件硬加「開啟介面」按鈕。窗口在限制網路和頂層導覽的 sandbox iframe 執行（HTML 上限 256 KiB、payload/result 各上限 16 KiB）；Go 插件仍在本機執行且不是安全沙箱，只導入並啟用可信程式碼。

你的個人協定插件留在本機使用者資料目錄；GitHub 僅公開通用範例 `plugins/examples/`，不包含個人插件、協定金鑰、使用者設定、抓包資料或建置後的 EXE。公開版使用者不會取得本機個人插件。

## 從原始碼建置

需求：Windows、Go 1.23+、Node.js/npm、WebView2 Runtime。重新產生 Windows 資源時另需 MinGW `windres`。前端 `dist/` 與 `app.syso` 是 Go 建置輸入，請保留。

```powershell
npm --prefix frontend ci
npm --prefix frontend run build
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

建置成品 `McpNet.exe` 不加入 Git；個人插件也由 `.gitignore` 排除。倉庫根目錄是本專案的 `deliverable/source/`，請勿改用上層工作區目錄作為發布根目錄。

## 目錄導覽

```text
.
├─ main.go, app.go, mcp.go, Config.go     Go / Wails 應用程式
├─ CommAnd/                               UI 命令與事件分派
├─ MapHash/                               請求／連線輔助
├─ Resource/                              內嵌腳本範本與資源
├─ frontend/src/                          Vue 前端原始碼
├─ frontend/dist/                         Go embed 使用的前端成品
├─ third_party/recovered-McpNet/          go.mod 本機 replace 核心
├─ build/                                 Windows 圖示與資源
├─ scripts/                               建置與維護腳本
├─ docs/                                  延伸技術文件
└─ plugins/examples/                      可公開的安全範例
```

## 授權與第三方元件

本專案採 MIT License。核心與前端包含第三方元件，仍適用其各自授權與版權聲明；發布或再散佈時請保留倉庫中的授權文件。
