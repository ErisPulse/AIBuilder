[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

<div align="center">

<img src="https://raw.githubusercontent.com/ErisPulse/ErisPulse/main/.github/assets/ErisPulseLogo.png" width="180" alt="AIBuilder" />

# AIBuilder

**ErisPulse 自然言語モジュールビルダー**

<p>
  <a href="https://github.com/ErisPulse/AIBuilder/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License"></a>
  <img src="https://raw.githubusercontent.com/ErisPulse/.github/main/assets/badges/official.svg" alt="ErisPulse">
</p>

</div>

---

OpenAI 互換 API を通じて、自然言語の要件から ErisPulse モジュール/アダプターのソースコードを生成します。ドキュメントは ErisPulse MCP Server（`mcp.erisdev.com`）からリアルタイムに検索され、生成されたコードはブラウザ内の ErisPulse インスタンス（Pyodide/WebAssembly）で実行され、ZIP としてダウンロードできます。

## オンライン

[builder.erisdev.com](https://builder.erisdev.com) — 本リポジトリの GitHub Pages デプロイ（`CNAME`）。

## ローカル実行

純粋な静的サイトで、ビルド手順はありません。ES Modules には HTTP サーバーが必要です（`file://` では開けません）：

```bash
git clone https://github.com/ErisPulse/AIBuilder.git
cd AIBuilder
python -m http.server 8000
# ブラウザで http://localhost:8000 を開く
```

- 初回起動時に Pyodide ランタイムと依存関係をダウンロード（約 20–40 MB）、以降はブラウザキャッシュから取得
- API アドレス / キー / モデル名は設定ウィザードで入力。キーはデフォルトで localStorage に保存（無効化可能）

## ブラウザ内インスタンス

サンドボックスは Pyodide（シングルスレッド WebAssembly）上で実際の ErisPulse インスタンスを実行します：

- 利用可能：モジュールライフサイクル、コマンド、イベント処理、`event.reply`、config の読み書き。KV ストレージはメモリ実装
- 利用不可：SQL/ORM/トランザクション、ネイティブスレッド、ファイル監視ホットリロード、ポートリッスン（Dashboard は実行できず、インスタンスコンソールが代替）

## 構成

```
AIBuilder/
├── index.html              # ページエントリー
├── CNAME                   # builder.erisdev.com
├── assets/
│   ├── css/
│   │   ├── base.css        # テーマ変数（ライト / ダーク / OLED）
│   │   └── builder.css     # コンポーネントスタイル、モバイル対応
│   ├── js/
│   │   ├── app.js          # エントリー初期化
│   │   ├── builder.js      # チャット、ツール呼び出し、セッション、ZIP
│   │   ├── sandbox.js      # インスタンスマネージャー（ステートマシン、タイムアウト保護）
│   │   ├── sandbox-worker.js # Pyodide Worker（フレームワーク起動、MockAdapter、ホットリロード）
│   │   ├── icons.js        # インライン SVG アイコン
│   │   ├── mcp.js          # MCP クライアント
│   │   ├── config.js       # サイト設定とデフォルト値
│   │   ├── i18n.js         # UI 翻訳
│   │   ├── state.js        # 設定の永続化
│   │   └── notify.js       # 通知
│   └── vendor/pyodide/     # セルフホスト Pyodide ランタイム
└── README.md
```

## 技術スタック

Vanilla JavaScript（ES6 Modules）、ビルドなし · [Pyodide](https://pyodide.org/)（ブラウザ内 Python）· [Marked.js](https://marked.js.org/) · [Prism.js](https://prismjs.com/) · [JSZip](https://stuk.github.io/jszip/) · インライン SVG アイコン · UI 言語：zh-CN / en / zh-TW / ja / ru

## ライセンス

[MIT License](LICENSE)
