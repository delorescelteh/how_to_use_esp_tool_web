# 燒錄 merged.bin 到 ESP32-C3

## 1. 開啟官方網頁工具

打開：

`https://espressif.github.io/esptool-js/`

這是 Espressif 官方提供的瀏覽器燒錄頁面。

## 2. 連接 ESP32-C3

用 USB 將板子接到電腦。  
若板子沒有自動進入下載模式，先手動操作：

1. 按住 `BOOT`
2. 按一下 `RST`
3. 放開 `BOOT`

## 3. 選擇序列埠

在網頁中點選連線按鈕後，瀏覽器會跳出可選的序列埠清單。

挑選你的板子對應的埠：

- 在 macOS 常見像是 `cu.usbserialxxxx` 或 `cu.wchusbserialxxx`
- 在 Windows 常見像是 `COM3`、`COM5`
- 在 Linux 常見像是 `/dev/ttyUSB0`

如果你不確定是哪一個：

- 先拔掉板子，記下清單
- 再插上板子，比對新增的那個埠

## 4. 新增燒錄項目

在燒錄區新增一筆檔案：

- 檔案：`merged.bin`
- 位址：`0x0`

如果畫面已有預設項目，請確認不要和你的 `merged.bin` 重複或衝突。

## 5. 開始燒錄

按下燒錄按鈕，等待進度完成。

正常情況下，你會看到：

- 連線成功
- 擦除 Flash
- 寫入映像檔
- 驗證完成

## 6. 重開機驗證

燒錄完成後：

1. 按一下 `RST`
2. 或重新插拔 USB
3. 觀察序列埠輸出或板子行為

若韌體有序列訊息，可以再用序列監控工具確認是否正常開機。

## 建議操作

- 一次只燒一塊板
- 燒錄時先關掉其他會占用序列埠的程式
- 不要同時開 Arduino IDE 的 Serial Monitor
- 不要同時開其他燒錄工具

## 何時不該用這個方法

如果你的韌體包內容是：

- `bootloader.bin`
- `partition-table.bin`
- `app.bin`

而不是單一 `merged.bin`，那就不要直接套這份單檔流程，應改成多檔多位址方式燒錄。
