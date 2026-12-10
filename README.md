[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

<div align="center">

<img src="https://raw.githubusercontent.com/ErisPulse/ErisPulse/main/.github/assets/ErisPulseLogo.png" width="180" alt="AIBuilder" />

# AIBuilder

**ErisPulse natural-language module builder**

<p>
  <a href="https://github.com/ErisPulse/AIBuilder/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License"></a>
  <img src="https://raw.githubusercontent.com/ErisPulse/.github/main/assets/badges/official.svg" alt="ErisPulse">
</p>

</div>

---

Generates ErisPulse module/adapter source code from natural-language requirements via an OpenAI-compatible API. Documentation is retrieved live from the ErisPulse MCP Server (`mcp.erisdev.com`); generated code runs in an in-browser ErisPulse instance (Pyodide/WebAssembly) and is packaged as a ZIP download.

## Online

[builder.erisdev.com](https://builder.erisdev.com) — GitHub Pages deployment of this repository (`CNAME`).

## Run locally

Static site, no build step. ES Modules require an HTTP server (`file://` does not work):

```bash
git clone https://github.com/ErisPulse/AIBuilder.git
cd AIBuilder
python -m http.server 8000
# open http://localhost:8000
```

- First launch downloads the Pyodide runtime and dependencies (~20–40 MB), then served from browser cache
- API address / key / model are set in the setup wizard; keys are stored in localStorage by default (can be disabled)

## In-browser instance

The sandbox runs a real ErisPulse instance under Pyodide (single-threaded WebAssembly):

- Works: module lifecycle, commands, event handling, `event.reply`, config read/write; KV storage is in-memory
- Not available: SQL/ORM/transactions, native threads, file-watch hot reload, port listening (Dashboard cannot run; the instance console replaces it)

## Structure

```
AIBuilder/
├── index.html              # page entry
├── CNAME                   # builder.erisdev.com
├── assets/
│   ├── css/
│   │   ├── base.css        # theme variables (light / dark / OLED)
│   │   └── builder.css     # component styles, mobile layout
│   ├── js/
│   │   ├── app.js          # entry initialization
│   │   ├── builder.js      # chat, tool calls, sessions, ZIP
│   │   ├── sandbox.js      # instance manager (state machine, timeouts)
│   │   ├── sandbox-worker.js # Pyodide Worker (framework bootstrap, MockAdapter, hot reload)
│   │   ├── icons.js        # inline SVG icons
│   │   ├── mcp.js          # MCP client
│   │   ├── config.js       # site config and defaults
│   │   ├── i18n.js         # UI translations
│   │   ├── state.js        # settings persistence
│   │   └── notify.js       # notifications
│   └── vendor/pyodide/     # self-hosted Pyodide runtime
└── README.md
```

## Tech stack

Vanilla JavaScript (ES6 Modules), no build step · [Pyodide](https://pyodide.org/) (in-browser Python) · [Marked.js](https://marked.js.org/) · [Prism.js](https://prismjs.com/) · [JSZip](https://stuk.github.io/jszip/) · inline SVG icons · UI languages: zh-CN / en / zh-TW / ja / ru

## License

[MIT License](LICENSE)
