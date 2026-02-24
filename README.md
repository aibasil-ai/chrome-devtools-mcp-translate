# Chrome DevTools MCP

[![npm chrome-devtools-mcp package](https://img.shields.io/npm/v/chrome-devtools-mcp.svg)](https://npmjs.org/package/chrome-devtools-mcp)

`chrome-devtools-mcp` 讓你的程式碼代理（如 Gemini、Claude、Cursor 或 Copilot）能夠控制並檢查一個正在運行的 Chrome 瀏覽器。它作為一個 Model-Context-Protocol (MCP) 伺服器，讓你的 AI 程式設計助理能夠使用完整的 Chrome DevTools 功能來進行可靠的自動化、深入的除錯與效能分析。

## [工具參考](./docs/tool-reference.md) | [變更日誌](./CHANGELOG.md) | [貢獻指南](./CONTRIBUTING.md) | [疑難排解](./docs/troubleshooting.md) | [設計原則](./docs/design-principles.md)

## 主要功能

- **獲取效能洞察**：使用 [Chrome DevTools](https://github.com/ChromeDevTools/devtools-frontend) 記錄追蹤並擷取可操作的效能洞察。
- **進階瀏覽器除錯**：分析網路請求、截圖並檢查瀏覽器主控台訊息（含 source-mapped 堆疊追蹤）。
- **可靠的自動化**：使用 [puppeteer](https://github.com/puppeteer/puppeteer) 在 Chrome 中自動化操作並自動等待操作結果。

## 免責聲明

`chrome-devtools-mcp` 會向 MCP 用戶端揭露瀏覽器實例的內容，允許它們檢查、除錯與修改瀏覽器或 DevTools 中的任何資料。避免與 MCP 用戶端分享你不希望洩漏的敏感或個人資訊。

效能工具可能會將追蹤中的 URL 傳送到 Google CrUX API 以擷取真實使用者體驗資料。這有助於透過將實際場域資料與實驗室資料並列，提供一個更完整的效能檢視。此資料由 [Chrome User Experience Report (CrUX)](https://developer.chrome.com/docs/crux) 收集。若要停用此功能，請以 `--no-performance-crux` 旗標啟動。

## **使用統計**

Google 會收集使用統計資料（例如工具呼叫成功率、延遲與環境資訊），以改善 Chrome DevTools MCP 的可靠性與效能。

資料收集預設為 **啟用**。你可以在啟動伺服器時加入 `--no-usage-statistics` 旗標來選擇退出：

```json
"args": ["-y", "chrome-devtools-mcp@latest", "--no-usage-statistics"]
```

Google 會依據 [Google 隱私權政策](https://policies.google.com/privacy) 處理這些資料。

Google 對 Chrome DevTools MCP 的使用統計收集與 Chrome 瀏覽器的使用統計是獨立的。選擇退出 Chrome 的統計並不會自動使你退出此工具的統計收集，反之亦然。

若設定了 CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS 或 CI 環境變數，則會停用收集。

## 要求

- [Node.js](https://nodejs.org/) v20.19 或更新的 [最新維護 LTS](https://github.com/nodejs/Release#release-schedule) 版本。
- [Chrome](https://www.google.com/chrome/) 當前穩定版本或更新版本。
- [npm](https://www.npmjs.com/)。

## 開始使用

將以下設定加入你的 MCP 用戶端：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

> [!NOTE]  
> 使用 `chrome-devtools-mcp@latest` 可確保你的 MCP 用戶端將始終使用最新版本的 Chrome DevTools MCP 伺服器。

如果你只想執行基本的瀏覽器任務，請使用 `--slim` 模式：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--slim", "--headless"]
    }
  }
}
```

請參閱 [Slim 工具參考](./docs/slim-tool-reference.md)。

### MCP 用戶端設定

<details>
  <summary>Amp</summary>
  請參照 https://ampcode.com/manual#mcp 並使用上面提供的設定。你也可以使用 CLI 安裝 Chrome DevTools MCP 伺服器：

```bash
amp mcp add chrome-devtools -- npx chrome-devtools-mcp@latest
```

</details>

<details>
  <summary>Antigravity</summary>

要使用 Chrome DevTools MCP 伺服器，請依照 <a href="https://antigravity.google/docs/mcp">Antigravity 的文件</a> 安裝自訂的 MCP 伺服器。將下列設定加入 MCP 伺服器設定：

```bash
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "chrome-devtools-mcp@latest",
        "--browser-url=http://127.0.0.1:9222",
        "-y"
      ]
    }
  }
}
```

這將使 Chrome DevTools MCP 伺服器自動連接到 Antigravity 正在使用的瀏覽器。如果你不是使用 9222 埠，請適當調整。

使用此方法時，Chrome DevTools MCP 不會自動啟動瀏覽器，因為 Chrome DevTools MCP 伺服器在 Antigravity 的內建瀏覽器中執行。如果瀏覽器尚未啟動，你必須先點擊右上角的 Chrome 圖示來啟動它。

</details>

<details>
  <summary>Claude Code</summary>

**透過 CLI 安裝（僅 MCP）**

使用 Claude Code CLI 新增 Chrome DevTools MCP 伺服器（<a href="https://code.claude.com/docs/en/mcp">指南</a>）：

```bash
claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest
```

**安裝為外掛（MCP + Skills）**

> [!NOTE]  
> 如果你之前已在 Claude Code 中安裝過 Chrome DevTools MCP，請先從你的安裝與設定檔中移除舊版。

要安裝包含 skills 的 Chrome DevTools MCP，請在 Claude Code 中加入市場註冊表：

```sh
/plugin marketplace add ChromeDevTools/chrome-devtools-mcp
```

然後安裝該外掛：

```sh
/plugin install chrome-devtools-mcp
```

重新啟動 Claude Code 以載入 MCP 伺服器與 skills（可用 `/skills` 檢查）。

</details>

<details>
  <summary>Cline</summary>
  請參照 https://docs.cline.bot/mcp/configuring-mcp-servers 並使用上面提供的設定。
</details>

<details>
  <summary>Codex</summary>
  請依照 <a href="https://developers.openai.com/codex/mcp/#configure-with-the-cli">configure MCP guide</a> 使用上面標準設定。你也可以使用 Codex CLI 安裝 Chrome DevTools MCP 伺服器：

```bash
codex mcp add chrome-devtools -- npx chrome-devtools-mcp@latest
```

**在 Windows 11 上**

透過更新 `.codex/config.toml` 設定 Chrome 安裝位置並增加啟動逾時，加入下列 `env` 與 `startup_timeout_ms` 參數：

```
[mcp_servers.chrome-devtools]
command = "cmd"
args = [
    "/c",
    "npx",
    "-y",
    "chrome-devtools-mcp@latest",
]
env = { SystemRoot="C:\\Windows", PROGRAMFILES="C:\\Program Files" }
startup_timeout_ms = 20_000
```

</details>

<details>
  <summary>Copilot CLI</summary>

啟動 Copilot CLI：

```
copilot
```

啟動新增 MCP 伺服器的對話，執行：

```
/mcp add
```

設定下列欄位後按 `CTRL+S` 儲存設定：

- **伺服器名稱：** `chrome-devtools`
- **伺服器類型：** `[1] Local`
- **指令：** `npx -y chrome-devtools-mcp@latest`

</details>

<details>
  <summary>Copilot / VS Code</summary>

**點選按鈕以安裝：**

[<img src="https://img.shields.io/badge/VS_Code-VS_Code?style=flat-square&label=Install%20Server&color=0098FF" alt="Install in VS Code">](https://vscode.dev/redirect/mcp/install?name=io.github.ChromeDevTools%2Fchrome-devtools-mcp&config=%7B%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22chrome-devtools-mcp%22%5D%2C%22env%22%3A%7B%7D%7D)

[<img src="https://img.shields.io/badge/VS_Code_Insiders-VS_Code_Insiders?style=flat-square&label=Install%20Server&color=24bfa5" alt="Install in VS Code Insiders">](https://insiders.vscode.dev/redirect?url=vscode-insiders%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522io.github.ChromeDevTools%252Fchrome-devtools-mcp%2522%252C%2522config%2522%253A%257B%2522command%2522%253A%2522npx%2522%252C%2522args%2522%253A%255B%2522-y%2522%252C%2522chrome-devtools-mcp%2522%255D%252C%2522env%2522%253A%257B%257D%257D%257D)

**或手動安裝：**

依照 MCP 安裝 <a href="https://code.visualstudio.com/docs/copilot/chat/mcp-servers#_add-an-mcp-server">指南</a>，使用上面的標準設定。你也可以使用 VS Code CLI 安裝 Chrome DevTools MCP 伺服器：

```bash
code --add-mcp '{"name":"io.github.ChromeDevTools/chrome-devtools-mcp","command":"npx","args":["-y","chrome-devtools-mcp"],"env":{}}'
```

</details>

<details>
  <summary>Cursor</summary>

**點選按鈕以安裝：**

[<img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Install in Cursor">](https://cursor.com/en/install-mcp?name=chrome-devtools&config=eyJjb21tYW5kIjoibnB4IC15IGNocm9tZS1kZXZ0b29scy1tY3BAbGF0ZXN0In0%3D)

**或手動安裝：**

前往 `Cursor Settings` -> `MCP` -> `New MCP Server`。使用上面提供的設定。

</details>

<details>
  <summary>Factory CLI</summary>
使用 Factory CLI 新增 Chrome DevTools MCP 伺服器（<a href="https://docs.factory.ai/cli/configuration/mcp">指南</a>）：

```bash
droid mcp add chrome-devtools "npx -y chrome-devtools-mcp@latest"
```

</details>

<details>
  <summary>Gemini CLI</summary>
使用 Gemini CLI 安裝 Chrome DevTools MCP 伺服器。

**專案範圍：**

```bash
# Either MCP only:
gemini mcp add chrome-devtools npx chrome-devtools-mcp@latest
# Or as a Gemini extension (MCP+Skills):
gemini extensions install --auto-update https://github.com/ChromeDevTools/chrome-devtools-mcp
```

**全域安裝：**

```bash
gemini mcp add -s user chrome-devtools npx chrome-devtools-mcp@latest
```

或參照 <a href="https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md#how-to-set-up-your-mcp-server">MCP 指南</a> 並使用上方標準設定。

</details>

<details>
  <summary>Gemini Code Assist</summary>
  請依照 <a href="https://cloud.google.com/gemini/docs/codeassist/use-agentic-chat-pair-programmer#configure-mcp-servers">configure MCP guide</a> 使用上面的標準設定。
</details>

<details>
  <summary>JetBrains AI Assistant & Junie</summary>

前往 `Settings | Tools | AI Assistant | Model Context Protocol (MCP)` -> `Add`。使用上面提供的設定。
以相同方式可在 JetBrains Junie 中於 `Settings | Tools | Junie | MCP Settings` -> `Add` 設定 chrome-devtools-mcp。

</details>

<details>
  <summary>Kiro</summary>

在 **Kiro Settings** 中，前往 `Configure MCP` > `Open Workspace or User MCP Config` > 使用上方的設定片段。

或從 IDE **活動列** > `Kiro` > `MCP Servers` > `Click Open MCP Config`，使用上方設定片段。

</details>

<details>
  <summary>Katalon Studio</summary>

Chrome DevTools MCP 伺服器可以透過 MCP 代理與 <a href="https://docs.katalon.com/katalon-studio/studioassist/mcp-servers/setting-up-chrome-devtools-mcp-server-for-studioassist">Katalon StudioAssist</a> 一起使用。

**步驟 1：** 依照 <a href="https://docs.katalon.com/katalon-studio/studioassist/mcp-servers/setting-up-mcp-proxy-for-stdio-mcp-servers">MCP 代理設定指南</a> 安裝 MCP 代理。

**步驟 2：** 使用代理啟動 Chrome DevTools MCP 伺服器：

```bash
mcp-proxy --transport streamablehttp --port 8080 -- npx -y chrome-devtools-mcp@latest
```

**注意：** 若 8080 已被佔用，可能需要選擇其他埠號。

**步驟 3：** 在 Katalon Studio 中，使用以下設定將伺服器加入 StudioAssist：

- **Connection URL：** `http://127.0.0.1:8080/mcp`
- **Transport type：** `HTTP`

連線後，Chrome DevTools MCP 的工具將可在 StudioAssist 中使用。

</details>

<details>
  <summary>OpenCode</summary>

將以下設定加入你的 `opencode.json` 檔案。如果你還沒有，請在 `~/.config/opencode/opencode.json` 建立一個（<a href="https://opencode.ai/docs/mcp-servers">指南</a>）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "chrome-devtools": {
      "type": "local",
      "command": ["npx", "-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

</details>

<details>
  <summary>Qoder</summary>

在 **Qoder Settings** 中，前往 `MCP Server` > `+ Add` > 使用上面提供的設定片段。

或參照 <a href="https://docs.qoder.com/user-guide/chat/model-context-protocol">MCP 指南</a> 並使用上方標準設定。

</details>

<details>
  <summary>Qoder CLI</summary>

使用 Qoder CLI 安裝 Chrome DevTools MCP 伺服器（<a href="https://docs.qoder.com/cli/using-cli#mcp-servsers">指南</a>）：

**專案範圍：**

```bash
qodercli mcp add chrome-devtools -- npx chrome-devtools-mcp@latest
```

**全域安裝：**

```bash
qodercli mcp add -s user chrome-devtools -- npx chrome-devtools-mcp@latest
```

</details>

<details>
  <summary>Visual Studio</summary>
  
  **點選按鈕以安裝：**
  
  [<img src="https://img.shields.io/badge/Visual_Studio-Install-C16FDE?logo=visualstudio&logoColor=white" alt="Install in Visual Studio">](https://vs-open.link/mcp-install?%7B%22name%22%3A%22chrome-devtools%22%2C%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22chrome-devtools-mcp%40latest%22%5D%7D)
</details>

<details>
  <summary>Warp</summary>

前往 `Settings | AI | Manage MCP Servers` -> `+ Add` 新增 MCP 伺服器（參見 https://docs.warp.dev/knowledge-and-collaboration/mcp#adding-an-mcp-server）。使用上方設定。

</details>

<details>
  <summary>Windsurf</summary>
  請參閱 <a href="https://docs.windsurf.com/windsurf/cascade/mcp#mcp-config-json">configure MCP guide</a> 並使用上方標準設定。
</details>

### 你的第一個提示

在你的 MCP 用戶端中輸入以下提示以檢查是否一切運作正常：

```
Check the performance of https://developers.chrome.com
```

你的 MCP 用戶端應該會開啟瀏覽器並記錄一份效能追蹤。

> [!NOTE]  
> 當 MCP 用戶端使用需要運行瀏覽器實例的工具時，MCP 伺服器會自動啟動瀏覽器。單獨連線到 Chrome DevTools MCP 伺服器本身不會自動啟動瀏覽器。

## 工具

若遇到任何問題，請查看我們的 [疑難排解指南](./docs/troubleshooting.md)。

<!-- BEGIN AUTO GENERATED TOOLS -->

- **輸入自動化** (8 個工具)
  - [`click`](docs/tool-reference.md#click)
  - [`drag`](docs/tool-reference.md#drag)
  - [`fill`](docs/tool-reference.md#fill)
  - [`fill_form`](docs/tool-reference.md#fill_form)
  - [`handle_dialog`](docs/tool-reference.md#handle_dialog)
  - [`hover`](docs/tool-reference.md#hover)
  - [`press_key`](docs/tool-reference.md#press_key)
  - [`upload_file`](docs/tool-reference.md#upload_file)
- **導覽自動化** (6 個工具)
  - [`close_page`](docs/tool-reference.md#close_page)
  - [`list_pages`](docs/tool-reference.md#list_pages)
  - [`navigate_page`](docs/tool-reference.md#navigate_page)
  - [`new_page`](docs/tool-reference.md#new_page)
  - [`select_page`](docs/tool-reference.md#select_page)
  - [`wait_for`](docs/tool-reference.md#wait_for)
- **模擬** (2 個工具)
  - [`emulate`](docs/tool-reference.md#emulate)
  - [`resize_page`](docs/tool-reference.md#resize_page)
- **效能** (4 個工具)
  - [`performance_analyze_insight`](docs/tool-reference.md#performance_analyze_insight)
  - [`performance_start_trace`](docs/tool-reference.md#performance_start_trace)
  - [`performance_stop_trace`](docs/tool-reference.md#performance_stop_trace)
  - [`take_memory_snapshot`](docs/tool-reference.md#take_memory_snapshot)
- **網路** (2 個工具)
  - [`get_network_request`](docs/tool-reference.md#get_network_request)
  - [`list_network_requests`](docs/tool-reference.md#list_network_requests)
- **除錯** (5 個工具)
  - [`evaluate_script`](docs/tool-reference.md#evaluate_script)
  - [`get_console_message`](docs/tool-reference.md#get_console_message)
  - [`list_console_messages`](docs/tool-reference.md#list_console_messages)
  - [`take_screenshot`](docs/tool-reference.md#take_screenshot)
  - [`take_snapshot`](docs/tool-reference.md#take_snapshot)

<!-- END AUTO GENERATED TOOLS -->

## 設定

Chrome DevTools MCP 伺服器支援下列設定選項：

<!-- BEGIN AUTO GENERATED OPTIONS -->

- **`--autoConnect`/ `--auto-connect`**
  若指定，會自動連接到在 channel 參數所指示的使用者資料目錄中運行的瀏覽器（Chrome 144+）。需要在 Chrome 實例中透過 chrome://inspect/#remote-debugging 啟動遠端除錯伺服器。
  - **類型：** boolean
  - **預設：** `false`

- **`--browserUrl`/ `--browser-url`, `-u`**
  連接到正在運行且可調試的 Chrome 實例（例如 `http://127.0.0.1:9222`）。更多細節請參見： https://github.com/ChromeDevTools/chrome-devtools-mcp#connecting-to-a-running-chrome-instance。
  - **類型：** string

- **`--wsEndpoint`/ `--ws-endpoint`, `-w`**
  連接到正在運行的 Chrome 實例的 WebSocket 端點（例如：ws://127.0.0.1:9222/devtools/browser/<id>）。為 --browserUrl 的替代方式。
  - **類型：** string

- **`--wsHeaders`/ `--ws-headers`**
  以 JSON 格式提供 WebSocket 連線的自訂標頭（例如：'{"Authorization":"Bearer token"}'）。僅在搭配 --wsEndpoint 時有效。
  - **類型：** string

- **`--headless`**
  是否以無頭（無 UI）模式執行。
  - **類型：** boolean
  - **預設：** `false`

- **`--executablePath`/ `--executable-path`, `-e`**
  自訂 Chrome 可執行檔的路徑。
  - **類型：** string

- **`--isolated`**
  若指定，會建立一個臨時的 user-data-dir，當瀏覽器關閉後會自動清理。預設為 false。
  - **類型：** boolean

- **`--userDataDir`/ `--user-data-dir`**
  Chrome 的使用者資料目錄路徑。預設為 $HOME/.cache/chrome-devtools-mcp/chrome-profile$CHANNEL_SUFFIX_IF_NON_STABLE
  - **類型：** string

- **`--channel`**
  指定應使用的不同 Chrome channel。預設為 stable channel 版本。
  - **類型：** string
  - **選項：** `stable`, `canary`, `beta`, `dev`

- **`--logFile`/ `--log-file`**
  寫入除錯日誌的檔案路徑。將環境變數 `DEBUG` 設為 `*` 可啟用詳細日誌。對提交錯誤報告很有幫助。
  - **類型：** string

- **`--viewport`**
  伺服器啟動的 Chrome 實例的初始視窗大小。例如 `1280x720`。在無頭模式下，最大為 3840x2160px。
  - **類型：** string

- **`--proxyServer`/ `--proxy-server`**
  傳遞給 Chrome 的代理伺服器設定，作為啟動瀏覽器時的 --proxy-server。詳情見 https://www.chromium.org/developers/design-documents/network-settings/ 。
  - **類型：** string

- **`--acceptInsecureCerts`/ `--accept-insecure-certs`**
  若啟用，會忽略與自簽或過期憑證相關的錯誤。請謹慎使用。
  - **類型：** boolean

- **`--experimentalScreencast`/ `--experimental-screencast`**
  開啟實驗性的螢幕投射工具（需要 ffmpeg）。請安裝 ffmpeg https://www.ffmpeg.org/download.html 並確保其在 MCP 伺服器的 PATH 中可用。
  - **類型：** boolean

- **`--chromeArg`/ `--chrome-arg`**
  傳遞給 Chrome 的額外參數。僅在 chrome-devtools-mcp 啟動 Chrome 時適用。
  - **類型：** array

- **`--ignoreDefaultChromeArg`/ `--ignore-default-chrome-arg`**
  明確停用 Chrome 的預設參數。僅在 chrome-devtools-mcp 啟動 Chrome 時適用。
  - **類型：** array

- **`--categoryEmulation`/ `--category-emulation`**
  設為 false 可排除與模擬相關的工具。
  - **類型：** boolean
  - **預設：** `true`

- **`--categoryPerformance`/ `--category-performance`**
  設為 false 可排除與效能相關的工具。
  - **類型：** boolean
  - **預設：** `true`

- **`--categoryNetwork`/ `--category-network`**
  設為 false 可排除與網路相關的工具。
  - **類型：** boolean
  - **預設：** `true`

- **`--performanceCrux`/ `--performance-crux`**
  設為 false 可停用將追蹤中的 URL 傳送到 CrUX API 以取得場域效能資料。
  - **類型：** boolean
  - **預設：** `true`

- **`--usageStatistics`/ `--usage-statistics`**
  設為 false 可選擇退出使用統計收集。Google 會收集使用資料以改善工具，並依 Google 隱私權政策（https://policies.google.com/privacy）處理。此設定與 Chrome 瀏覽器的統計為獨立。若設定了 CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS 或 CI 環境變數，則會停用。
  - **類型：** boolean
  - **預設：** `true`

- **`--slim`**
  只曝露一組「精簡」的 3 個工具，涵蓋導覽、腳本執行與截圖，適合基本瀏覽器任務。
  - **類型：** boolean

<!-- END AUTO GENERATED OPTIONS -->

透過 JSON 設定中的 `args` 屬性傳遞。例如：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "chrome-devtools-mcp@latest",
        "--channel=canary",
        "--headless=true",
        "--isolated=true"
      ]
    }
  }
}
```

### 使用自訂標頭以 WebSocket 連線

你可以直接連接到 Chrome 的 WebSocket 端點並包含自訂標頭（例如用於驗證）：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "chrome-devtools-mcp@latest",
        "--wsEndpoint=ws://127.0.0.1:9222/devtools/browser/<id>",
        "--wsHeaders={\"Authorization\":\"Bearer YOUR_TOKEN\"}"
      ]
    }
  }
}
```

要從正在運行的 Chrome 實例取得 WebSocket 端點，請造訪 `http://127.0.0.1:9222/json/version` 並查找 `webSocketDebuggerUrl` 欄位。

你也可以執行 `npx chrome-devtools-mcp@latest --help` 來查看所有可用的設定選項。

## 概念

### 使用者資料目錄

`chrome-devtools-mcp` 會使用下列使用者資料目錄來啟動 Chrome 的 stable channel 實例：

- Linux / macOS：$HOME/.cache/chrome-devtools-mcp/chrome-profile-$CHANNEL
- Windows: %HOMEPATH%/.cache/chrome-devtools-mcp/chrome-profile-$CHANNEL

使用者資料目錄在執行間不會被清除，並且在所有 `chrome-devtools-mcp` 的執行間共用。將 `isolated` 選項設定為 `true` 可改用臨時的使用者資料目錄，該目錄會在瀏覽器關閉後自動清理。

### 連接到正在運行的 Chrome 實例

預設情況下，Chrome DevTools MCP 伺服器會啟動一個新的 Chrome 實例並使用專屬的設定檔。但在某些情況下這可能不是理想的：

- 當你想在手動網站測試與代理驅動測試之間維持相同的應用程式狀態。
- 當 MCP 需要登入網站時。有些帳號在瀏覽器透過 WebDriver（Chrome DevTools MCP 伺服器的預設啟動機制）被控制時可能會阻止登入。
- 如果你的 LLM 在沙盒環境內執行，但你想連接到在沙盒外執行的 Chrome 實例。

在這些情況下，請先啟動 Chrome，然後讓 Chrome DevTools MCP 伺服器連接到它。有兩種方法可做到這點：

- **自動連接（Chrome 144 可用）**：最適合在手動與代理驅動測試間共享狀態。
- **透過遠端除錯埠的手動連接**：最適合在沙盒環境內執行 MCP 時使用。

#### 自動連接到正在運行的 Chrome 實例

**步驟 1：** 在 Chrome 中設定遠端除錯

在 Chrome (>= M144) 中，請執行下列步驟以設定遠端除錯：

1. 造訪 `chrome://inspect/#remote-debugging` 以啟用遠端除錯。
2. 依照對話介面指示允許或拒絕傳入的除錯連線。

**步驟 2：** 將 Chrome DevTools MCP 伺服器設定為自動連接到正在運行的 Chrome 實例

要讓 `chrome-devtools-mcp` 伺服器連接到正在運行的 Chrome 實例，請在 MCP 伺服器啟動參數中使用 `--autoConnect`。

以下程式碼範例示範 gemini-cli 的設定：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest", "--autoConnect"]
    }
  }
}
```

**步驟 3：** 測試你的設定

請確保瀏覽器已在執行。開啟 gemini-cli 並執行下列提示：

```none
Check the performance of https://developers.chrome.com
```

> [!NOTE]  
> <code>autoConnect</code> 選項需要使用者先啟動 Chrome。如果使用者有多個活動的設定檔，MCP 伺服器將連接到預設的設定檔（由 Chrome 決定）。MCP 伺服器可存取所選設定檔的所有開啟視窗。

Chrome DevTools MCP 伺服器會嘗試連接到你正在運行的 Chrome 實例，並顯示一個對話方塊，要求使用者授權。

點選 **Allow**（允許）會使 Chrome DevTools MCP 伺服器開啟 [developers.chrome.com](http://developers.chrome.com) 並進行效能追蹤。

#### 使用埠轉發的手動連接

你可以使用 `--browser-url` 選項連接到正在運行的 Chrome 實例。這在你在無法啟動新 Chrome 實例的沙盒環境中執行 MCP 伺服器時特別有用。

以下為連接正在運行的 Chrome 實例的步驟指南：

**步驟 1：設定 MCP 用戶端**

將 `--browser-url` 選項新增到你的 MCP 用戶端設定中。該選項的值應為正在運行的 Chrome 實例的 URL。`http://127.0.0.1:9222` 為常見預設值。

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "chrome-devtools-mcp@latest",
        "--browser-url=http://127.0.0.1:9222"
      ]
    }
  }
}
```

**步驟 2：啟動 Chrome 瀏覽器**

> [!WARNING]  
> 啟用遠端除錯埠會在運行的瀏覽器實例上開啟一個除錯埠。任何在你機器上的應用程式都能連接到該埠並控制瀏覽器。當除錯埠開啟時，請確保你沒有在瀏覽敏感網站。

使用遠端除錯埠啟動 Chrome 瀏覽器前，請先關閉所有正在執行的 Chrome 實例。你選擇的埠號必須與在 MCP 用戶端設定中 `--browser-url` 指定的埠相同。

出於安全考量，[在啟用遠端除錯埠時 Chrome 要求使用非預設的使用者資料目錄](https://developer.chrome.com/blog/remote-debugging-port)。你可以使用 `--user-data-dir` 標誌指定自訂目錄，確保你的常用瀏覽設定檔與資料不會暴露於除錯階段。

**macOS**

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222 --user-data-dir=/tmp/chrome-profile-stable
```

**Linux**

```bash
/usr/bin/google-chrome --remote-debugging-port=9222 --user-data-dir=/tmp/chrome-profile-stable
```

**Windows**

```bash
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="%TEMP%\chrome-profile-stable"
```

**步驟 3：** 測試你的設定

在配置 MCP 用戶端並啟動 Chrome 瀏覽器後，你可以在 MCP 用戶端執行一個簡單提示來測試你的設定：

```
Check the performance of https://developers.chrome.com
```

你的 MCP 用戶端應該會連接到正在運行的 Chrome 實例並接收一份效能報告。

如果你遇到 VM 與主機之間的埠轉發問題，請參閱 [`docs/troubleshooting.md`](./docs/troubleshooting.md#remote-debugging-between-virtual-machine-vm-and-host-fails) 中的「虛擬機（VM）與主機之間的遠端除錯失敗」章節。

欲了解更多遠端除錯細節，請參閱 [Chrome DevTools 文件](https://developer.chrome.com/docs/devtools/remote-debugging/)。

### 在 Android 上除錯 Chrome

請參閱 [這些指示](./docs/debugging-android.md)。

## 已知限制

請參閱 [疑難排解](./docs/troubleshooting.md)。