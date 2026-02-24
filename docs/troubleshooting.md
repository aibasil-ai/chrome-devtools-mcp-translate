# 疑難排解

## 一般建議

- 執行 `npx chrome-devtools-mcp@latest --help` 以測試 MCP 伺服器是否在你的機器上執行。
- 確保你的 MCP 用戶端使用與終端機相同的 npm 與 node 版本。
- 在設定 MCP 用戶端時，試著使用 `npx` 的 `--yes` 參數來自動接受安裝提示。
- 在 `chrome-devtools-mcp` 伺服器的輸出中尋找具體錯誤。通常如果你的用戶端是整合開發環境 (IDE)，日誌會在輸出窗格中。

## 偵錯

以啟用偵錯並指定日誌檔案的方式啟動 MCP 伺服器：

- `DEBUG=* npx chrome-devtools-mcp@latest --log-file=/path/to/chrome-devtools-mcp.log`

在使用用戶端時，使用 `.mcp.json` 進行偵錯：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "chrome-devtools-mcp@latest",
        "--log-file",
        "/path/to/chrome-devtools-mcp.log"
      ],
      "env": {
        "DEBUG": "*"
      }
    }
  }
}
```

## 特定問題

### `Error [ERR_MODULE_NOT_FOUND]: Cannot find module ...`

這通常表示正在使用不受支援的 Node 版本，或 `npm`/`npx` 快取已損壞。試著清除快取、解除安裝 `chrome-devtools-mcp` 並重新安裝。可透過執行以下指令清除快取：

```sh
rm -rf ~/.npm/_npx # NOTE: this might remove other installed npx executables.
npm cache clean --force
```

### `Target closed` 錯誤

這表示瀏覽器無法啟動。確認沒有其他 Chrome 執行個體正在執行，或關閉它們。確保你已安裝最新的穩定版 Chrome，並且你的系統能夠執行 Chrome（參考 https://support.google.com/chrome/a/answer/7100626?hl=en）。

### 在 macOS 上使用 Web Bluetooth 時 Chrome 當機

在 macOS 上，由 MCP 用戶端應用程式（例如 Claude Desktop）啟動的 Chrome，當出現 Web Bluetooth 提示時可能會當機。這是由於 macOS 隱私權限（TCC）違規所致。

解決方法：在「系統設定 > 隱私與安全性 > 藍牙」中，授予 MCP 用戶端應用程式藍牙權限。授權後，重新啟動該用戶端應用程式並開始新的 MCP 工作階段。

### 虛擬機 (VM) 與主機之間的遠端偵錯失敗

當嘗試從虛擬機（VM）連接到在主機上執行的 Chrome 時，Chrome 可能會因為 Host 標頭驗證而拒絕連線。你可以透過在 VM 與主機之間建立 SSH 隧道來繞過此限制。在 VM 中執行：

```sh
ssh -N -L 127.0.0.1:9222:127.0.0.1:9222 <user>@<host-ip>
```

在 VM 中將 MCP 連線設定指向 `http://127.0.0.1:9222`。這允許開發者工具（DevTools）在不觸發 Host 驗證錯誤的情況下存取主機瀏覽器。

### 作業系統沙箱

某些 MCP 用戶端允許使用 macOS Seatbelt 或 Linux 容器來沙箱化 MCP 伺服器。如果啟用了沙箱，`chrome-devtools-mcp` 將無法啟動需要權限來建立自身沙箱的 Chrome。作為變通方法，可以在你的 MCP 用戶端中為 `chrome-devtools-mcp` 停用沙箱，或使用 `--browser-url` 連接到你在 MCP 用戶端沙箱外手動啟動的 Chrome 實例。

### WSL

預設情況下，WSL 中的 `chrome-devtools-mcp` 需要在 Linux 環境內安裝 Chrome。雖然它通常會嘗試在 Windows 端啟動 Chrome，但目前由於一個已知的 WSL 問題（https://github.com/microsoft/WSL/issues/14201）而失敗。請確保你使用的是與 Chrome 相容的 Linux 發行版（參考 https://support.google.com/chrome/a/answer/7100626）。

可能的變通方法包括：

- 安裝 Google Chrome 到 WSL：
  - `wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb`
  - `sudo dpkg -i google-chrome-stable_current_amd64.deb`

- 使用鏡像網路（Mirrored networking）：
  1. 設定 WSL 的鏡像網路（參考 https://learn.microsoft.com/en-us/windows/wsl/networking）。
  2. 在 Windows 端啟動 Chrome：
     `chrome.exe --remote-debugging-port=9222 --user-data-dir=C:\path\to\dir`
  3. 使用以下方式啟動 `chrome-devtools-mcp`：
     `npx chrome-devtools-mcp --browser-url http://127.0.0.1:9222`

- 使用 Powershell 或 Git Bash 取代 WSL。