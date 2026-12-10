[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

<div align="center">

<img src="https://raw.githubusercontent.com/ErisPulse/ErisPulse/main/.github/assets/ErisPulseLogo.png" width="180" alt="AIBuilder" />

# AIBuilder

**ErisPulse 自然語言模組產生器**

<p>
  <a href="https://github.com/ErisPulse/AIBuilder/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License"></a>
  <img src="https://raw.githubusercontent.com/ErisPulse/.github/main/assets/badges/official.svg" alt="ErisPulse">
</p>

</div>

---

透過 OpenAI 相容 API，將自然語言需求產生為 ErisPulse 模組/適配器原始碼。文件經 ErisPulse MCP Server（`mcp.erisdev.com`）即時檢索；產生的程式碼在瀏覽器內的 ErisPulse 實例（Pyodide/WebAssembly）中執行，打包為 ZIP 下載。

## 線上體驗

[builder.erisdev.com](https://builder.erisdev.com) — 本倉庫的 GitHub Pages 部署（`CNAME`）。

## 本機執行

純靜態頁面，無建置步驟。ES Modules 需要 HTTP 伺服器（不能用 `file://` 直接開啟）：

```bash
git clone https://github.com/ErisPulse/AIBuilder.git
cd AIBuilder
python -m http.server 8000
# 瀏覽器開啟 http://localhost:8000
```

- 首次啟動下載 Pyodide 執行環境與相依套件（約 20–40 MB），之後走瀏覽器快取
- API 位址 / Key / 模型名稱在設定精靈中填寫；金鑰預設儲存在 localStorage（可關閉）

## 瀏覽器內實例

沙箱在 Pyodide（單執行緒 WebAssembly）中執行真實的 ErisPulse 實例：

- 可用：模組生命週期、命令、事件處理、`event.reply`、config 讀寫；KV 儲存為記憶體實作
- 不可用：SQL/ORM/交易、原生執行緒、檔案監視熱重載、連接埠監聽（Dashboard 無法執行，由實例主控台代替）

## 專案結構

```
AIBuilder/
├── index.html              # 頁面入口
├── CNAME                   # builder.erisdev.com
├── assets/
│   ├── css/
│   │   ├── base.css        # 主題變數（亮 / 暗 / OLED）
│   │   └── builder.css     # 元件樣式與行動裝置適配
│   ├── js/
│   │   ├── app.js          # 入口初始化
│   │   ├── builder.js      # 對話、工具呼叫、工作階段、ZIP
│   │   ├── sandbox.js      # 實例管理器（狀態機、逾時保護）
│   │   ├── sandbox-worker.js # Pyodide Worker（框架引導、MockAdapter、熱重載）
│   │   ├── icons.js        # 內嵌 SVG 圖示
│   │   ├── mcp.js          # MCP 用戶端
│   │   ├── config.js       # 站點設定與預設值
│   │   ├── i18n.js         # 多語言文案
│   │   ├── state.js        # 設定持久化
│   │   └── notify.js       # 提示工具
│   └── vendor/pyodide/     # 自託管 Pyodide 執行環境
└── README.md
```

## 技術堆疊

原生 JavaScript（ES6 Modules），無建置步驟 · [Pyodide](https://pyodide.org/)（瀏覽器內 Python）· [Marked.js](https://marked.js.org/) · [Prism.js](https://prismjs.com/) · [JSZip](https://stuk.github.io/jszip/) · 內嵌 SVG 圖示 · 介面語言：zh-CN / en / zh-TW / ja / ru

## 授權

[MIT License](LICENSE)
