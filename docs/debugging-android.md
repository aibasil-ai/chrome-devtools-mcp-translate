# 實驗性功能：在 Android 上除錯 Chrome

這是一項實驗性功能，因為 Puppeteer 並未正式支援以 Android 上的 Chrome 為目標。

以下工作流程適用於大多數使用者。如需更多協助，請參閱 [疑難排解：DevTools 未偵測到 Android 裝置](https://developer.chrome.com/docs/devtools/remote-debugging#troubleshooting)。

1. 在你的 Android 裝置上開啟「開發人員選項」畫面。參閱 [在裝置上設定開發人員選項](https://developer.android.com/studio/debug/dev-options.html)。
2. 選取「啟用 USB 偵錯」。
3. 使用 USB 線將你的 Android 裝置直接連接到開發機。
4. 在開發機上設定從開發機到 Android 裝置的埠轉發：
   ```shell
   adb forward tcp:9222 localabstract:chrome_devtools_remote
   ```
5. 設定你的 MCP 伺服器以連線到 Chrome
   ```json
   "chrome-devtools": {
     "command": "npx",
     "args": [
       "chrome-devtools-mcp@latest",
       "--wsEndpoint=ws://127.0.0.1:9222/devtools/browser/"
     ],
     "trust": true
   }
   ```
6. 在你的程式碼代理中執行下列提示以測試設定：
   ```none
   Check the performance of developers.chrome.com
   ```

Chrome DevTools MCP 伺服器現在應該可以控制你 Android 裝置上的 Chrome。