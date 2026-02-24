---
name: chrome-devtools
description: 透過 MCP 使用 Chrome DevTools 以進行高效率的除錯、診斷與瀏覽器自動化。當需要除錯網頁、自動化瀏覽器互動、分析效能或檢查網路請求時使用。本功能不適用於 `--slim` 模式（MCP 設定）。
---

## 核心概念

**Browser lifecycle（瀏覽器生命週期）**: 瀏覽器會在首次呼叫工具時自動啟動，使用可持久化的 Chrome 配置檔。可在 MCP 伺服器設定中透過 CLI 參數進行設定：`npx chrome-devtools-mcp@latest --help`。

**Page selection（頁面選擇）**: 工具會針對目前選取的頁面操作。使用 `list_pages` 查看可用頁面，然後用 `select_page` 切換上下文。

**Element interaction（元素互動）**: 使用 `take_snapshot` 取得頁面結構與元素 `uid`。每個元素都有唯一的 `uid` 以供互動使用。若找不到元素，請重新擷取快照 —— 元素可能已被移除或頁面已變更。

## 工作流程模式

### 在與頁面互動之前

1. 導航：`navigate_page` 或 `new_page`
2. 等待：若你知道要等待的內容，使用 `wait_for` 確保內容已載入。
3. 擷取快照：`take_snapshot` 以了解頁面結構
4. 互動：使用快照中的元素 `uid` 執行 `click`、`fill` 等操作。

### 高效率資料擷取

- 對於大型輸出（截圖、快照、追蹤檔）使用 `filePath` 參數
- 使用分頁（`pageIdx`、`pageSize`）與過濾（`types`）以最小化資料量
- 在輸入行為中設定 `includeSnapshot: false`，除非你需要更新後的頁面狀態

### 工具選擇

- **自動化/互動**：`take_snapshot`（以文字為主、更快、較適合自動化）
- **視覺檢視**：`take_screenshot`（使用者需要查看視覺狀態時）
- **額外細節**：對於無法從可及性樹取得的資料，使用 `evaluate_script`

### 平行執行

可以平行發送多個工具呼叫，但要維持正確順序：navigate → wait → snapshot → interact。

## 疑難排解

若 `chrome-devtools-mcp` 無法滿足需求，請引導使用者改用 Chrome DevTools 使用者介面：

- https://developer.chrome.com/docs/devtools
- https://developer.chrome.com/docs/devtools/ai-assistance

若在啟動 `chrome-devtools-mcp` 或 Chrome 時發生錯誤，請參考：https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/troubleshooting.md。