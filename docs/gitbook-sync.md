# 同步到 GitBook

## 目標

這個專案已經採用 GitBook 常見文件結構：

- 根目錄 `README.md`
- `docs/SUMMARY.md`
- 各章節 Markdown 檔

因此可以直接拿去做 GitBook 同步來源。

## 建議做法

1. 把這個專案放進一個 Git repository
2. 推到 GitHub
3. 在 GitBook 中把該 repository 設成內容來源

## 建議的最小目錄

```text
how_to_use_esp_tool_web/
├── README.md
└── docs/
    ├── SUMMARY.md
    ├── quickstart.md
    ├── overview.md
    ├── prepare.md
    ├── flash-merged-bin.md
    ├── troubleshooting.md
    └── gitbook-sync.md
```

## 若你要推到 GitHub

可用這類流程：

```bash
cd /Users/delorescelteh/.openclaw/workspace/projects/how_to_use_esp_tool_web
git init
git add .
git commit -m "Add ESP tool web flashing guide for ESP32-C3"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

## GitBook 端設定建議

- Repository root：專案根目錄
- 主要文件入口：`README.md`
- 章節導覽：`docs/SUMMARY.md`

## 後續可再補強的內容

- 加入實際操作截圖
- 加入不同作業系統的序列埠辨識範例
- 加入 `merged.bin` 與多檔燒錄的差異圖
- 加入常見板子的 boot / reset 按鍵照片
