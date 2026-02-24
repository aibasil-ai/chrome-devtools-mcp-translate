<!-- AUTO GENERATED DO NOT EDIT - run 'npm run docs' to update-->

# Chrome DevTools MCP Tool Reference (~6885 cl100k_base tokens)

- **[Input automation](#input-automation)** (8 tools)
  - [`click`](#click)
  - [`drag`](#drag)
  - [`fill`](#fill)
  - [`fill_form`](#fill_form)
  - [`handle_dialog`](#handle_dialog)
  - [`hover`](#hover)
  - [`press_key`](#press_key)
  - [`upload_file`](#upload_file)
- **[Navigation automation](#navigation-automation)** (6 tools)
  - [`close_page`](#close_page)
  - [`list_pages`](#list_pages)
  - [`navigate_page`](#navigate_page)
  - [`new_page`](#new_page)
  - [`select_page`](#select_page)
  - [`wait_for`](#wait_for)
- **[Emulation](#emulation)** (2 tools)
  - [`emulate`](#emulate)
  - [`resize_page`](#resize_page)
- **[Performance](#performance)** (4 tools)
  - [`performance_analyze_insight`](#performance_analyze_insight)
  - [`performance_start_trace`](#performance_start_trace)
  - [`performance_stop_trace`](#performance_stop_trace)
  - [`take_memory_snapshot`](#take_memory_snapshot)
- **[Network](#network)** (2 tools)
  - [`get_network_request`](#get_network_request)
  - [`list_network_requests`](#list_network_requests)
- **[Debugging](#debugging)** (5 tools)
  - [`evaluate_script`](#evaluate_script)
  - [`get_console_message`](#get_console_message)
  - [`list_console_messages`](#list_console_messages)
  - [`take_screenshot`](#take_screenshot)
  - [`take_snapshot`](#take_snapshot)

## Input automation

### `click`

**Description:** 點擊所提供的元素

**Parameters:**

- **uid** (string) **(required)**: 頁面內容快照中元素的 uid
- **dblClick** (boolean) _(optional)_: 設為 true 以執行雙擊。預設為 false。
- **includeSnapshot** (boolean) _(optional)_: 是否在回應中包含快照。預設為 false。

---

### `drag`

**Description:** 將一個元素拖曳到另一個元素上

**Parameters:**

- **from_uid** (string) **(required)**: 要拖曳的元素在頁面內容快照中的 uid
- **to_uid** (string) **(required)**: 要放置到的目標元素在頁面內容快照中的 uid
- **includeSnapshot** (boolean) _(optional)_: 是否在回應中包含快照。預設為 false。

---

### `fill`

**Description:** 在 input、textarea 中輸入文字或從 <select> 元素選取一個選項。

**Parameters:**

- **uid** (string) **(required)**: 頁面內容快照中元素的 uid
- **value** (string) **(required)**: 要填入的值
- **includeSnapshot** (boolean) _(optional)_: 是否在回應中包含快照。預設為 false。

---

### `fill_form`

**Description:** 一次填寫多個表單元素

**Parameters:**

- **elements** (array) **(required)**: 要填寫的快照元素陣列。
- **includeSnapshot** (boolean) _(optional)_: 是否在回應中包含快照。預設為 false。

---

### `handle_dialog`

**Description:** 若瀏覽器開啟了對話框，使用此指令來處理它

**Parameters:**

- **action** (enum: "accept", "dismiss") **(required)**: 決定要接受或取消對話框
- **promptText** (string) _(optional)_: 可選的文字，輸入到對話框中的提示欄位。

---

### `hover`

**Description:** 對所提供的元素執行滑鼠懸停（hover）

**Parameters:**

- **uid** (string) **(required)**: 頁面內容快照中元素的 uid
- **includeSnapshot** (boolean) _(optional)_: 是否在回應中包含快照。預設為 false。

---

### `press_key`

**Description:** 按下一個鍵或按鍵組合。當其他輸入方法（例如 [`fill`](#fill)）無法使用時（例如鍵盤捷徑、導覽鍵或特殊按鍵組合），請使用此指令。

**Parameters:**

- **key** (string) **(required)**: 一個鍵或一組按鍵（例如 "Enter", "Control+A", "Control++", "Control+Shift+R"）。可用的修飾鍵：Control、Shift、Alt、Meta
- **includeSnapshot** (boolean) _(optional)_: 是否在回應中包含快照。預設為 false。

---

### `upload_file`

**Description:** 透過提供的元素上傳檔案。

**Parameters:**

- **filePath** (string) **(required)**: 要上傳之檔案的本機路徑
- **uid** (string) **(required)**: 檔案輸入元素的 uid，或會在頁面上開啟檔案選擇器的元素之 uid（來自頁面內容快照）
- **includeSnapshot** (boolean) _(optional)_: 是否在回應中包含快照。預設為 false。

---

## Navigation automation

### `close_page`

**Description:** 依據索引關閉頁面。最後一個打開的頁面無法關閉。

**Parameters:**

- **pageId** (number) **(required)**: 要關閉的頁面 ID。呼叫 [`list_pages`](#list_pages) 以列出頁面。

---

### `list_pages`

**Description:** 取得瀏覽器中開啟的頁面清單。

**Parameters:** 無

---

### `navigate_page`

**Description:** 將目前選取的頁面導向到指定 URL。

**Parameters:**

- **handleBeforeUnload** (enum: "accept", "decline") _(optional)_: 是否自動接受或拒絕此導覽期間觸發的 beforeunload 對話框。預設為 accept。
- **ignoreCache** (boolean) _(optional)_: 重新載入時是否忽略快取。
- **initScript** (string) _(optional)_: 在每次新文件載入時，在其他腳本之前執行的 JavaScript 腳本，用於下一次導覽。
- **timeout** (integer) _(optional)_: 最大等待時間（毫秒）。若設為 0，將使用預設超時。
- **type** (enum: "url", "back", "forward", "reload") _(optional)_: 使用 URL、歷史記錄的上一頁或下一頁，或重新載入來導覽頁面。
- **url** (string) _(optional)_: 目標 URL（僅在 type=url 時使用）

---

### `new_page`

**Description:** 建立一個新頁面

**Parameters:**

- **url** (string) **(required)**: 在新頁面中載入的 URL。
- **background** (boolean) _(optional)_: 是否在背景開啟頁面而不將其帶到最前方。預設為 false（前景）。
- **isolatedContext** (string) _(optional)_: 若指定，頁面會在具有該名稱的獨立瀏覽器上下文中建立。相同瀏覽器上下文中的頁面共享 cookies 和儲存；不同上下文中的頁面則完全隔離。
- **timeout** (integer) _(optional)_: 最大等待時間（毫秒）。若設為 0，將使用預設超時。

---

### `select_page`

**Description:** 選取一個頁面作為未來工具呼叫的上下文。

**Parameters:**

- **pageId** (number) **(required)**: 要選取的頁面 ID。呼叫 [`list_pages`](#list_pages) 以取得可用頁面。
- **bringToFront** (boolean) _(optional)_: 是否將頁面聚焦並帶到最前方。

---

### `wait_for`

**Description:** 等待指定文字在已選取的頁面上出現。

**Parameters:**

- **text** (string) **(required)**: 頁面上要出現的文字
- **timeout** (integer) _(optional)_: 最大等待時間（毫秒）。若設為 0，將使用預設超時。

---

## Emulation

### `emulate`

**Description:** 在已選取的頁面上模擬各種功能。

**Parameters:**

- **colorScheme** (enum: "dark", "light", "auto") _(optional)_: 模擬深色或淺色模式。設為 "auto" 以重置為預設。
- **cpuThrottlingRate** (number) _(optional)_: 代表 CPU 降速因子。將速率設為 1 以停用節流。若省略，節流設定保持不變。
- **geolocation** (unknown) _(optional)_: 要模擬的地理位置。設為 null 以清除定位覆蓋。
- **networkConditions** (enum: "No emulation", "Offline", "Slow 3G", "Fast 3G", "Slow 4G", "Fast 4G") _(optional)_: 模擬網路節流。設為 "No emulation" 以停用。若省略，條件保持不變。
- **userAgent** (unknown) _(optional)_: 要模擬的使用者代理（User Agent）。設為 null 以清除使用者代理覆蓋。
- **viewport** (unknown) _(optional)_: 要模擬的視窗大小（viewport）。設為 null 以重設為預設 viewport。

---

### `resize_page`

**Description:** 調整所選取頁面視窗尺寸，使頁面具有指定的大小

**Parameters:**

- **height** (number) **(required)**: 頁面高度
- **width** (number) **(required)**: 頁面寬度

---

## Performance

### `performance_analyze_insight`

**Description:** 針對在追蹤記錄結果中突顯的一組 Performance Insight，提供該特定 Insight 的詳細資訊。

**Parameters:**

- **insightName** (string) **(required)**: 想要取得更多資訊的 Insight 名稱。例如: "DocumentLatency" 或 "LCPBreakdown"
- **insightSetId** (string) **(required)**: 特定 insight 集合的 id。僅使用「可用 insight 集合」列表中提供的 id。

---

### `performance_start_trace`

**Description:** 在已選取的頁面上開始記錄效能追蹤。可用來查找效能問題與改進頁面效能的洞見。它也會回報該頁面的 Core Web Vital（CWV）分數。

**Parameters:**

- **autoStop** (boolean) **(required)**: 決定是否自動停止追蹤記錄。
- **reload** (boolean) **(required)**: 決定在啟動追蹤後，是否自動重新載入目前選取的頁面。如需在 reload 或 autoStop 設為 true 時導覽到正確的 URL，請在開始追蹤之前使用 [`navigate_page`](#navigate_page) 工具。
- **filePath** (string) _(optional)_: 要儲存原始追蹤資料的絕對檔案路徑，或相對於目前工作目錄的檔案路徑。例如 trace.json.gz（壓縮）或 trace.json（未壓縮）。

---

### `performance_stop_trace`

**Description:** 停止在已選取頁面上活動中的效能追蹤記錄。

**Parameters:**

- **filePath** (string) _(optional)_: 要儲存原始追蹤資料的絕對檔案路徑，或相對於目前工作目錄的檔案路徑。例如 trace.json.gz（壓縮）或 trace.json（未壓縮）。

---

### `take_memory_snapshot`

**Description:** 擷取目前選取頁面的記憶體 heapsnapshot，以協助記憶體洩漏除錯

**Parameters:**

- **filePath** (string) **(required)**: 要儲存 heapsnapshot 的 .heapsnapshot 檔案路徑。

---

## Network

### `get_network_request`

**Description:** 透過可選的 reqid 取得網路請求；若省略則回傳 DevTools Network 面板中目前選取的請求。

**Parameters:**

- **reqid** (number) _(optional)_: 網路請求的 reqid。若省略則回傳 DevTools Network 面板中目前選取的請求。
- **requestFilePath** (string) _(optional)_: 要將請求主體儲存到的絕對或相對路徑。若省略，主體會內嵌回傳。
- **responseFilePath** (string) _(optional)_: 要將回應主體儲存到的絕對或相對路徑。若省略，主體會內嵌回傳。

---

### `list_network_requests`

**Description:** 列出自上次導覽以來，針對目前選取頁面的所有請求。

**Parameters:**

- **includePreservedRequests** (boolean) _(optional)_: 設為 true 以回傳過去 3 次導覽中保留的請求。
- **pageIdx** (integer) _(optional)_: 要回傳的頁碼（0 起）。若省略，回傳第一頁。
- **pageSize** (integer) _(optional)_: 要回傳的最大請求數量。若省略，回傳所有請求。
- **resourceTypes** (array) _(optional)_: 過濾請求，只回傳指定資源類型的請求。若省略或為空，回傳所有請求。

---

## Debugging

### `evaluate_script`

**Description:** 在目前選取的頁面內評估一個 JavaScript 函數。回傳結果為 JSON，因此回傳值必須可被 JSON 序列化。

**Parameters:**

- **function** (string) **(required)**: 要在目前選取頁面中由工具執行的 JavaScript 函數宣告。
  Example without arguments: `() => {
  return document.title
}` or `async () => {
  return await fetch("example.com")
}`.
  Example with arguments: `(el) => {
  return el.innerText;
}`

- **args** (array) _(optional)_: 要傳遞給該函數的可選參數列表。

---

### `get_console_message`

**Description:** 透過其 ID 取得一則 console 訊息。你可以呼叫 [`list_console_messages`](#list_console_messages) 以取得所有訊息。

**Parameters:**

- **msgid** (number) **(required)**: 列出之 console 訊息中某則訊息在頁面上的 msgid

---

### `list_console_messages`

**Description:** 列出自上次導覽以來，針對目前選取頁面的所有 console 訊息。

**Parameters:**

- **includePreservedMessages** (boolean) _(optional)_: 設為 true 以回傳過去 3 次導覽中保留的訊息。
- **pageIdx** (integer) _(optional)_: 要回傳的頁碼（0 起）。若省略，回傳第一頁。
- **pageSize** (integer) _(optional)_: 要回傳的最大訊息數量。若省略，回傳所有訊息。
- **types** (array) _(optional)_: 過濾訊息，只回傳指定類型的訊息。若省略或為空，回傳所有訊息。

---

### `take_screenshot`

**Description:** 擷取頁面或元素的螢幕截圖。

**Parameters:**

- **filePath** (string) _(optional)_: 要儲存截圖的絕對路徑，或相對於目前工作目錄的路徑；若提供則不會將截圖附在回應中，而是儲存到該路徑。
- **format** (enum: "png", "jpeg", "webp") _(optional)_: 儲存截圖的格式類型。預設為 "png"
- **fullPage** (boolean) _(optional)_: 設為 true 時擷取整個頁面的截圖，而非目前可見的視窗。與 uid 不相容。
- **quality** (number) _(optional)_: JPEG 與 WebP 格式的壓縮品質（0-100）。數值越高品質越好但檔案越大。PNG 格式會被忽略。
- **uid** (string) _(optional)_: 頁面內容快照中元素的 uid。若省略則擷取整個頁面的截圖。

---

### `take_snapshot`

**Description:** 根據無障礙（a11y）樹擷取目前選取頁面的文字快照。該快照會列出頁面元素以及唯一識別碼（uid）。請務必使用最新的快照。建議優先擷取快照而非螢幕截圖。快照會指出 DevTools Elements 面板中所選取的元素（若有）。

**Parameters:**

- **filePath** (string) _(optional)_: 要儲存快照的絕對路徑，或相對於目前工作目錄的路徑；若提供則不會將快照附在回應中，而是儲存到該路徑。
- **verbose** (boolean) _(optional)_: 是否包含無障礙樹中所有可用的詳細資訊。預設為 false。

---