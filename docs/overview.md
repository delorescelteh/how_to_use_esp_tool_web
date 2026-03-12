# 工具與適用情境

## 這是什麼

`esptool-js` 是 Espressif 提供的瀏覽器版燒錄工具頁面，可透過 Web Serial 與 ESP 晶片通訊：

- 官方工具頁：`https://espressif.github.io/esptool-js/`
- 原始碼：`https://github.com/espressif/esptool-js`

## 這份文件適合誰

- 不想安裝 Python 版 `esptool.py` 的使用者
- 只需要偶爾燒錄韌體的測試者
- 需要用圖形介面引導終端使用者的人
- 已經拿到 `merged.bin`，只想快速刷進 `ESP32-C3` 的人

## 這份文件不處理的情況

- 韌體是多個 bin 檔，且每個檔案要放不同位址
- 你需要自訂分割表或做量產腳本
- 你需要離線自動化、批次燒錄或 CI/CD

遇到這些情況時，改用命令列版 `esptool.py` 通常更穩定也更容易追蹤。

## 瀏覽器需求

建議使用桌面版：

- `Google Chrome`
- `Microsoft Edge`

原因是這個工具依賴 Web Serial。若瀏覽器不支援 Web Serial，網頁就無法選擇序列埠。
