# 如何貢獻

我們很樂意接受您對此專案的修補與貢獻。

## 在您開始之前

### 簽署我們的貢獻者授權協議

對此專案的貢獻必須附帶
[貢獻者授權協議](https://cla.developers.google.com/about)（CLA）。
您（或您的雇主）保留對您貢獻的著作權；這只是授權我們將您的貢獻作為專案的一部分使用與再發行。

如果您或您目前的雇主已經簽署過 Google CLA（即便是針對其他專案），通常不需要再次簽署。

請造訪 <https://cla.developers.google.com/> 以查看您目前的協議或簽署新的協議。

### 檢閱我們的社群準則

本專案遵循
[Google 的開放原始碼社群準則](https://opensource.google/conduct/)。

## 貢獻流程

### 程式碼審查

所有提交（包括專案成員的提交）都需要經過審查。我們使用 GitHub 的 pull request 來處理此流程。請參考
[GitHub 說明](https://help.github.com/articles/about-pull-requests/) 以取得使用 pull request 的更多資訊。

### Conventional commits

請在 PR 與 commit 標題中遵循 [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)。

## 安裝

確認您正在使用 .nvmrc 中指定的 node 版本，然後執行以下命令：

```sh
git clone https://github.com/ChromeDevTools/chrome-devtools-mcp.git
cd chrome-devtools-mcp
npm ci
npm run build
```

### 使用 @modelcontextprotocol/inspector 測試

```sh
npx @modelcontextprotocol/inspector node build/src/index.js
```

### 使用 MCP 用戶端測試

將 MCP 伺服器加入您用戶端的設定檔。

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "node",
      "args": ["/path-to/build/src/index.js"]
    }
  }
}
```

#### 與 VS Code SSH 一起使用

當執行 `@modelcontextprotocol/inspector` 時，它會啟動 2 個服務 — 分別在埠 `6274` 與 `6277`。
通常 VS Code 會自動偵測並轉發 `6274`，但常會無法偵測到 `6277`，因此您需要手動轉發該埠。

### 偵錯

若要將除錯日誌寫入工作目錄中的 `log.txt`，請使用以下命令執行：

```sh
npx @modelcontextprotocol/inspector node build/src/index.js --log-file=/your/desired/path/log.txt
```

您也可以像往常一樣使用 `DEBUG` 環境變數來控制要記錄的分類。

### 更新文件

當新增工具或更新工具名稱或描述時，請務必執行 `npm run docs` 來產生工具參考文件。

### 對 Evals 的貢獻

我們使用 Gemini 來評估位於 `scripts/eval_scenarios` 的 MCP 伺服器工具。
每個 scenario 都是匯出一個實作 `TestScenario` 的 TypeScript 檔案。

- **prompt**：傳送給模型的提示（prompt）。
- **maxTurns**：對話的最大回合數。
- **expectations**：一個函式，用來驗證模型所做的工具呼叫。
- **htmlRoute**（選用）：在特定路徑提供測試所需的自訂 HTML 內容。

我們期望測試能檢查工具是否被正確使用，但不應過於僵化地斷言。若參數可能會變動（例如自然語言推理的結果），請避免斷言精確的參數值，但應確保核心參數（例如 URL 或選擇器）是正確的。

範例：

```ts
import {TestScenario} from '../eval_gemini.js';

export const scenario: TestScenario = {
  prompt: 'Navigate to example.com',
  maxTurns: 2,
  expectations: calls => {
    // Check that at least one call was 'browse_page'
    const navigation = calls.find(c => c.name === 'browse_page');
    if (!navigation) throw new Error('Model did not browse the page');
    // Verify essential args
    if (navigation.args.url !== 'http://example.com') {
      throw new Error(`Wrong URL: ${navigation.args.url}`);
    }
  },
};
```