# 簡體中文 Markdown → 台灣繁體中文 轉換工具

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/parrotchang/simplified-to-tw-markdown/blob/main/simplified_to_tw_converter.ipynb)
[![Platform](https://img.shields.io/badge/platform-Google%20Colab-orange)](https://colab.research.google.com)

透過 [OpenCC](https://github.com/BYVoid/OpenCC) 將簡體中文 Markdown 檔案一鍵轉換為台灣語氣的繁體中文，保留所有 Markdown 語法與程式碼區塊格式。

---

## ✨ 功能特色

- **一鍵轉換**：在 Google Colab 上無需安裝任何本地環境
- **台灣用語**：使用 `s2twp` 模式，自動替換為台灣慣用詞彙
- **Markdown 友好**：標記語法、程式碼區塊、連結等均完整保留
- **批次處理**：支援一次上傳並轉換多個 `.md` 檔案
- **即時預覽**：轉換完成後可並排比對簡繁差異
- **直接下載**：轉換結果可直接從 Colab 下載

---

## 🚀 快速開始

### 方法一：直接在 Colab 開啟（推薦）

點擊上方的 **Open in Colab** 徽章，即可直接在瀏覽器中開啟並執行。

### 方法二：手動上傳

1. 前往 [Google Colab](https://colab.research.google.com)
2. 上傳 `simplified_to_tw_converter.ipynb`
3. 依序執行每個 Cell

---

## 📋 使用步驟

| Step | 說明 |
|------|------|
| Step 1 | 安裝 OpenCC（`pip install opencc-python-reimplemented`） |
| Step 2 | 上傳簡體中文 `.md` 檔案 |
| Step 3 | 確認轉換設定（預設 `s2twp`） |
| Step 4 | 執行轉換 |
| Step 5 | 預覽轉換後內容 |
| Step 6 | 並排比對簡繁差異 |
| Step 7 | 下載轉換結果 |

---

## 🔧 OpenCC 轉換模式說明

| 模式 | 說明 |
|------|------|
| `s2t` | 簡體 → 繁體（通用） |
| `s2tw` | 簡體 → 台灣繁體（字形） |
| `s2twp` | 簡體 → 台灣繁體 + 台灣慣用詞 ✅ **預設** |

### 台灣用語替換範例

| 簡體 | 台灣繁體 |
|------|----------|
| 软件 | 軟體 |
| 鼠标 | 滑鼠 |
| 视频 | 影片 |
| 内存 | 記憶體 |
| 硬盘 | 硬碟 |
| 网络 | 網路 |
| 程序 | 程式 |
| 打印机 | 印表機 |

---

## 📁 專案結構

```
simplified-to-tw-markdown/
├── simplified_to_tw_converter.ipynb  # 主要 Colab Notebook
├── sample_simplified.md              # 範例簡體中文 Markdown
├── LICENSE                           # MIT 授權
└── README.md                         # 本說明文件
```

---

## ❓ 常見問題

**Q：Markdown 語法會被破壞嗎？**
A：不會。OpenCC 只轉換中文字元，`#`、`**`、`-`、程式碼等符號不受影響。

**Q：程式碼區塊內的中文註解會被轉換嗎？**
A：會。OpenCC 轉換所有中文，包含程式碼內的中文註解。若需保留特定區段，請轉換前先移除，轉換後再補回。

**Q：支援哪些檔案格式？**
A：目前支援 `.md` 純文字檔案。其他純文字格式（如 `.txt`、`.rst`）原則上也相容，但未經完整測試。

---

## 🤝 貢獻

歡迎提交 Issue 或 Pull Request！

1. Fork 本專案
2. 建立你的 Feature Branch（`git checkout -b feature/amazing-feature`）
3. Commit 變更（`git commit -m 'Add amazing feature'`）
4. Push 到 Branch（`git push origin feature/amazing-feature`）
5. 開啟 Pull Request

---

## 📄 授權

本專案採用 [MIT License](LICENSE) 開源授權。

---

## 🙏 致謝

- [OpenCC](https://github.com/BYVoid/OpenCC) — 繁簡中文轉換核心引擎
- [opencc-python-reimplemented](https://github.com/yichen0831/opencc-python) — Python 封裝版本
