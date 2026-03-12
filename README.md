# 如何使用 ESP Tool Web 燒錄 ESP32-C3

這是一份繁體中文教學文件，說明如何使用 Espressif 官方的網頁燒錄工具 `esptool-js`，把單一 `merged.bin` 韌體刷進 `ESP32-C3`。

## 這份教學能幫你做什麼

- 用瀏覽器直接燒錄，不先安裝 Python 版 `esptool.py`
- 適用「單一檔案」的 `merged.bin` 韌體包
- 以 `ESP32-C3` 板子為主
- 可作為 GitBook 文件站內容來源

## 你只需要準備

- 一塊 `ESP32-C3`
- 一個 `merged.bin`
- 一條可傳資料的 USB 線
- `Chrome` 或 `Microsoft Edge`

## 最短路徑

1. 打開 `https://espressif.github.io/esptool-js/`
2. 接上 `ESP32-C3`
3. 選擇序列埠
4. 匯入 `merged.bin`
5. 位址填 `0x0`
6. 開始燒錄

## 文件導覽

- [快速開始](/Users/delorescelteh/.openclaw/workspace/projects/how_to_use_esp_tool_web/docs/quickstart.md)
- [工具與適用情境](/Users/delorescelteh/.openclaw/workspace/projects/how_to_use_esp_tool_web/docs/overview.md)
- [事前準備](/Users/delorescelteh/.openclaw/workspace/projects/how_to_use_esp_tool_web/docs/prepare.md)
- [燒錄 merged.bin 到 ESP32-C3](/Users/delorescelteh/.openclaw/workspace/projects/how_to_use_esp_tool_web/docs/flash-merged-bin.md)
- [常見問題排除](/Users/delorescelteh/.openclaw/workspace/projects/how_to_use_esp_tool_web/docs/troubleshooting.md)
- [同步到 GitBook](/Users/delorescelteh/.openclaw/workspace/projects/how_to_use_esp_tool_web/docs/gitbook-sync.md)

完整章節目錄請看 [docs/SUMMARY.md](/Users/delorescelteh/.openclaw/workspace/projects/how_to_use_esp_tool_web/docs/SUMMARY.md)。
