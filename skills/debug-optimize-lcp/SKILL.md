---
name: debug-optimize-lcp
description: Guides debugging and optimizing Largest Contentful Paint (LCP) using Chrome DevTools MCP tools. Use this skill whenever the user asks about LCP performance, slow page loads, Core Web Vitals optimization, or wants to understand why their page's main content takes too long to appear. Also use when the user mentions "largest contentful paint", "page load speed", "CWV", or wants to improve how fast their hero image or main content renders.
---

## 什麼是 LCP 以及為何重要

Largest Contentful Paint (LCP) 衡量頁面主要內容顯示的速度。它是從導航開始到視窗中最大的一張圖片或文字區塊呈現的時間。

- **良好**：2.5 秒或以下
- **需要改善**：2.5–4.0 秒
- **差**：大於 4.0 秒

LCP 是一項直接影響使用者體驗和搜尋排名的核心網路生命力指標（Core Web Vitals）。在 73% 的行動頁面上，LCP 元素是圖片。

## LCP 子部分拆解

每個頁面的 LCP 可拆成四個連續的子部分，彼此沒有空隙或重疊。了解哪一個子部分成為瓶頸是有效優化的關鍵。

| 子部分                         | 理想 LCP 百分比 | 衡量內容                                         |
| ----------------------------- | -------------- | ---------------------------------------------- |
| **Time to First Byte (TTFB)** | ~40%           | 從導航開始 → 接收到 HTML 的第一個位元組         |
| **Resource load delay**       | <10%           | 從 TTFB → 瀏覽器開始載入 LCP 資源               |
| **Resource load duration**    | ~40%           | 下載 LCP 資源所需的時間                         |
| **Element render delay**      | <10%           | LCP 資源下載完成 → LCP 元素呈現                 |

「延遲」子部分應盡可能接近零。如果任一延遲子部分相對於總 LCP 很大，那應先從那裡優化。

常見陷阱：優化其中一個子部分（例如壓縮圖片以縮短載入時間）卻不檢查其他子部分。如果真正的瓶頸是渲染延遲，較小的圖片不會有幫助——節省的時間只會轉移到渲染延遲上。

## 除錯工作流程

依序執行以下步驟。每個步驟都建立在前一個步驟的基礎上。

### 步驟 1：錄製效能追蹤

前往該頁面，然後重新載入並錄製追蹤，以擷取包含 LCP 的完整頁面載入流程：

1. 使用 `navigate_page` 前往目標 URL。
2. 使用 `performance_start_trace`，設定 `reload: true` 與 `autoStop: true`。

追蹤結果會包含 LCP 時間與可用的 insight 集合。請記下輸出中的 insight 集合 ID — 下一步會用到它們。

### 步驟 2：分析 LCP Insights

使用 `performance_analyze_insight` 深入檢視 LCP 專屬的 insight。於追蹤結果中尋找這些 insight 名稱：

- **LCPBreakdown** — 顯示四個 LCP 子部分及各自的時間。
- **DocumentLatency** — 影響 TTFB 的伺服器回應時間問題。
- **RenderBlocking** — 阻礙 LCP 元素渲染的資源。
- **LCPDiscovery** — LCP 資源是否能在早期被瀏覽器發現。

呼叫 `performance_analyze_insight` 時，使用 insight 名稱與來自追蹤結果的 insight 集合 ID。

### 步驟 3：識別 LCP 元素

使用 `evaluate_script` 並執行位於 [references/lcp-snippets.md](references/lcp-snippets.md) 的「Identify LCP Element snippet」，以揭露 LCP 元素的標籤、資源 URL 與原始時間資料。

`url` 欄位會告訴你在網路瀑布圖中要找的資源。如果 `url` 為空，則 LCP 元素為文字（沒有要載入的資源）。

### 步驟 4：檢查網路瀑布圖

使用 `list_network_requests` 檢視 LCP 資源相對於其他資源的載入時間：

- 呼叫 `list_network_requests` 並用 `resourceTypes: ["Image", "Font"]` 篩選（根據步驟 3 的結果調整）。
- 再用 LCP 資源的 request ID 呼叫 `get_network_request` 取得完整細節。

主要檢查項目：

- **開始時間**：與 HTML 文件與第一個資源比較。如果 LCP 資源開始載入的時間遠晚於第一個資源，代表有資源載入延遲需消除。
- **持續時間**：若資源載入時間很長，表示檔案太大或伺服器回應緩慢。

### 步驟 5：檢查 HTML 是否有常見問題

使用 `evaluate_script` 並執行位於 [references/lcp-snippets.md](references/lcp-snippets.md) 的「Audit Common Issues snippet」，檢查是否有在視窗範圍內的 lazy-loaded 圖片、缺少 fetchpriority，或阻礙渲染的腳本。

## 優化策略

在識別出瓶頸子部分後，套用以下優先順序的修正措施。

### 1. 消除資源載入延遲（目標：<10%）

最常見的瓶頸。LCP 資源應該立即開始載入。

- 根本原因：LCP 圖片透過 JS/CSS 載入、使用 `data-src`，或設定了 `loading="lazy"`。
- 修正：使用標準的 `<img>` 與 `src`。絕對不要對 LCP 圖片使用 lazy-loading。
- 修正：若圖片無法在 HTML 中被提早發現，加入 `<link rel="preload" fetchpriority="high">`。
- 修正：在 LCP 的 `<img>` 標籤上加入 `fetchpriority="high"`。

### 2. 消除元素渲染延遲（目標：<10%）

元素應在下載完成後立即渲染。

- 根本原因：巨大樣式表、位於 `<head>` 的同步腳本，或主執行緒被阻塞。
- 修正：內聯關鍵 CSS，延遲非關鍵的 CSS/JS。
- 修正：拆分會長時間佔用主執行緒的任務。
- 修正：使用伺服器端渲染（SSR），使該元素存在於初始 HTML 中。

### 3. 減少資源載入時長（目標：~40%）

讓資源更小或更快傳遞。

- 修正：使用現代格式（WebP、AVIF）與響應式圖片（`srcset`）。
- 修正：從 CDN 提供資源。
- 修正：設定 `Cache-Control` 標頭。
- 修正：若 LCP 是文字且被網頁字型阻擋，使用 `font-display: swap`。

### 4. 減少 TTFB（目標：~40%）

HTML 文件本身抵達得太慢。

- 修正：減少重導向並優化伺服器回應時間。
- 修正：在邊緣快取 HTML（CDN）。
- 修正：確保頁面有資格使用 back/forward cache（bfcache）。

## 驗證修正與模擬

- 驗證：重新執行追蹤（使用 `performance_start_trace` 並設定 `reload: true`），比較新的子部分拆解。瓶頸應會縮小。
- 模擬：實驗室測量與真實世界不同。使用 `emulate` 在受限條件下測試：
  - 使用 `emulate`，設定 `networkConditions: "Fast 3G"` 與 `cpuThrottlingRate: 4`。
  - 這能顯示僅在較慢連線/裝置上可見的問題。