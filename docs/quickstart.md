# 快速開始

如果你手上已經有：

- 一台 `ESP32-C3` 裝置
- 一個 `merged.bin`
- 一條可傳輸資料的 USB 線
- `Chrome` 或 `Microsoft Edge`

那可以直接照下面做。

## 最短流程

1. 用 `Chrome` 或 `Edge` 打開 Espressif 官方網頁工具：  
   `https://espressif.github.io/esptool-js/`
2. 將 `ESP32-C3` 用 USB 接到電腦。
3. 如果板子沒有自動進入下載模式，按住 `BOOT`，再按一下 `RST`，之後放開 `BOOT`。
4. 在網頁裡選擇序列埠。
5. 新增一筆燒錄項目：
   - 檔案：`merged.bin`
   - 位址：`0x0`
6. 按下燒錄。
7. 完成後重開機，確認韌體是否正常啟動。

## 這份指南的核心觀念

`merged.bin` 是已經合併好的映像檔，通常代表你不需要再分別填入 `bootloader.bin`、`partitions.bin`、`app.bin` 等多個檔案。  
在常見流程下，這種檔案會從 `0x0` 開始燒錄。

如果你的供應商或韌體提供者有另外指定燒錄位址，請優先採用對方文件。
