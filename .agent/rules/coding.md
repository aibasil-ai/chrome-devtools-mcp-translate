---
trigger: always_on
---

# 指示

- 僅使用 `package.json` 中的 scripts 來執行命令。
- 使用 `npm run build` 執行 tsc 並測試建置。
- 使用 `npm run test` 來建置並執行測試，執行所有測試以驗證正確性。
- 使用 `npm run test path-to-test.ts` 來建置並執行單一測試檔，例如，`npm run test tests/McpContext.test.ts`。
- 使用 `npm run format` 修正格式並解決 lint 錯誤。

## TypeScript 規則

- 不要使用 `any` 型別。
- 不要使用 `as` 關鍵字進行型別斷言。
- 不要使用 `!` 運算子作為型別斷言。
- 不要使用 `// @ts-ignore` 註解。
- 不要使用 `// @ts-nocheck` 註解。
- 不要使用 `// @ts-expect-error` 註解。
- 偏好使用 `for..of` 而非 `forEach`。