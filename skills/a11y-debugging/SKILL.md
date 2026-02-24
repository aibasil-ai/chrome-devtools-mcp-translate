---
name: a11y-debugging
description: Uses Chrome DevTools MCP for accessibility (a11y) debugging and auditing based on web.dev guidelines. Use when testing semantic HTML, ARIA labels, focus states, keyboard navigation, tap targets, and color contrast.
---

## 核心概念

**無障礙樹 vs DOM**：以視覺方式隱藏元素（例如 `CSS opacity: 0`）對螢幕閱讀器的行為與 `display: none` 或 `aria-hidden="true"` 不同。`take_snapshot` 工具回傳的是頁面的無障礙樹（accessibility tree），它代表輔助技術「所見」，因此在語意結構上是最可靠的事實來源。

**閱讀 web.dev 文件**：如果你需要查找特定的可及性指引（例如 `https://web.dev/articles/accessible-tap-targets`），可以在 URL 後加上 `.md.txt`（例如 `https://web.dev/articles/accessible-tap-targets.md.txt`）來取得乾淨的原始 markdown 版本。這樣更容易閱讀！

## 工作流程模式

### 1. 瀏覽器問題與稽核

Chrome 會自動檢查常見的可及性問題。先使用 `list_console_messages` 檢查這些原生稽核：

- `types`: `["issue"]`
- `includePreservedMessages`: `true`（以捕捉在頁面載入期間發生的問題）

這常常會揭露遺漏的標籤、無效的 ARIA 屬性以及其他嚴重錯誤，無需手動深入調查。

### 2. 語意與結構

無障礙樹會揭露標題階層與語意地標（landmarks）。

1.  導覽到該頁面。
2.  使用 `take_snapshot` 擷取無障礙樹。
3.  **檢查標題層級**：確保標題層級（`h1`、`h2`、`h3` 等）合乎邏輯且沒有跳層。快照會包含標題角色。
4.  **內容重新排序**：驗證 DOM 的順序（驅動無障礙樹）是否與視覺閱讀順序相符。使用 `take_screenshot` 檢查視覺版面，並將其與快照結構比對，以捕捉因 CSS float 或絕對定位而導致的邏輯流程混亂。

### 3. 標籤、表單與文字替代

1.  在 `take_snapshot` 的輸出中定位按鈕、輸入欄位與圖片。
2.  確保互動性元素具有可及名稱（accessible name），例如如果按鈕只有圖示，按鈕不應該只顯示 `""`。
3.  **孤立的輸入欄位**：確認所有表單輸入都有對應的標籤。使用 `evaluate_script` 檢查缺少 `id`（供 `label[for]` 使用）或 `aria-label` 的輸入：
    ```js
    () =>
      Array.from(document.querySelectorAll('input, select, textarea'))
        .filter(i => {
          const hasId = i.id && document.querySelector(`label[for="${i.id}"]`);
          const hasAria =
            i.getAttribute('aria-label') || i.getAttribute('aria-labelledby');
          return !hasId && !hasAria && !i.closest('label');
        })
        .map(i => ({
          tag: i.tagName,
          id: i.id,
          name: i.name,
          placeholder: i.placeholder,
        }));
    ```

````

4.  檢查圖片是否有 `alt` 文字。

### 4. 焦點與鍵盤導覽

在沒有視覺回饋的情況下測試「鍵盤陷阱」以及正確的焦點管理，需追蹤目前的聚焦元素。

1.  使用 `press_key` 工具與 `"Tab"` 或 `"Shift+Tab"` 來移動焦點。
2.  使用 `take_snapshot` 擷取更新後的無障礙樹。
3.  在快照中定位被標記為已聚焦（focused）的元素，以驗證焦點是否移到預期的互動元素。
4.  如果開啟了 modal，焦點必須移入 modal 並在關閉前「困住」在 modal 內。

### 5. 點擊目標與視覺

根據 web.dev，點擊目標應至少為 48x48 像素且有足夠間距。由於無障礙樹不會顯示尺寸，可使用 `evaluate_script`：

```js
// Usage in console: copy, paste, and call with element: fn(element)
el => {
 const rect = el.getBoundingClientRect();
 return {width: rect.width, height: rect.height};
};
````

請將快照中元素的 `uid` 作為參數傳給 `evaluate_script`。

### 6. 色彩對比

要驗證色彩對比比率，先檢查原生的可及性問題：

1.  使用 `list_console_messages`，參數為 `types: ["issue"]`。
2.  在輸出中查找 "Low Contrast"（低對比）相關問題。

如果原生稽核未報告問題（在某些無頭環境中可能會發生），或你需要手動檢查特定元素，可使用下列腳本作為退而求其次的近似檢查。

注意：此腳本使用簡化演算法，可能無法考慮透明度、漸層或背景圖片。若需生產等級的稽核，請考慮注入 `axe-core`。

```js
el => {
  function getRGB(colorStr) {
    const match = colorStr.match(/rgba?\((\d+),\s*(\d+),\s*(\d+)/);
    return match
      ? [parseInt(match[1]), parseInt(match[2]), parseInt(match[3])]
      : [255, 255, 255];
  }
  function luminance(r, g, b) {
    const a = [r, g, b].map(function (v) {
      v /= 255;
      return v <= 0.03928 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4);
    });
    return a[0] * 0.2126 + a[1] * 0.7152 + a[2] * 0.0722;
  }

  const style = window.getComputedStyle(el);
  const fg = getRGB(style.color);
  let bg = getRGB(style.backgroundColor);

  // Basic contrast calculation (Note: Doesn't account for transparency over background images)
  const l1 = luminance(fg[0], fg[1], fg[2]);
  const l2 = luminance(bg[0], bg[1], bg[2]);
  const ratio = (Math.max(l1, l2) + 0.05) / (Math.min(l1, l2) + 0.05);

  return {
    color: style.color,
    bg: style.backgroundColor,
    contrastRatio: ratio.toFixed(2),
  };
};
```

請將元素的 `uid` 傳入以測試是否符合 WCAG AA（一般文字為 4.5:1，大字體為 3:1）。

### 7. 全站檢查

驗證在元件測試中常被忽略的文件層級可及性設定：

```js
() => ({
  lang:
    document.documentElement.lang ||
    'MISSING - Screen readers need this for pronunciation',
  title: document.title || 'MISSING - Required for context',
  viewport:
    document.querySelector('meta[name="viewport"]')?.content ||
    'MISSING - Check for user-scalable=no (bad practice)',
  reducedMotion: window.matchMedia('(prefers-reduced-motion: reduce)').matches
    ? 'Enabled'
    : 'Disabled',
});
```

## 疑難排解

如果標準的 a11y 查詢失敗或 `evaluate_script` 片段回傳非預期結果：

- 視覺檢查：如果自動化腳本無法判定對比（例如文字在漸層或複雜背景圖上），使用 `take_screenshot` 擷取該元素。雖然模型無法從影像中精確量測對比比率，但可以視覺上評估可讀性並辨識明顯問題。