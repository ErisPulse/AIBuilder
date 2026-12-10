[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

<div align="center">

<img src="https://raw.githubusercontent.com/ErisPulse/ErisPulse/main/.github/assets/ErisPulseLogo.png" width="180" alt="AIBuilder" />

# AIBuilder

**ErisPulse 自然语言模块生成器**

<p>
  <a href="https://github.com/ErisPulse/AIBuilder/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License"></a>
  <img src="https://raw.githubusercontent.com/ErisPulse/.github/main/assets/badges/official.svg" alt="ErisPulse">
</p>

</div>

---

通过 OpenAI 兼容 API，把自然语言需求生成为 ErisPulse 模块/适配器源码。文档经 ErisPulse MCP Server（`mcp.erisdev.com`）实时检索；生成的代码在浏览器内的 ErisPulse 实例（Pyodide/WebAssembly）中运行，打包为 ZIP 下载。

## 在线体验

[builder.erisdev.com](https://builder.erisdev.com) — 本仓库的 GitHub Pages 部署（`CNAME`）。

## 本地运行

纯静态页面，无构建步骤。ES Modules 需要 HTTP 服务器（不能用 `file://` 直接打开）：

```bash
git clone https://github.com/ErisPulse/AIBuilder.git
cd AIBuilder
python -m http.server 8000
# 浏览器访问 http://localhost:8000
```

- 首次启动下载 Pyodide 运行时与依赖（约 20–40 MB），之后走浏览器缓存
- API 地址 / Key / 模型名在配置向导中填写；密钥默认保存在 localStorage（可关闭）

## 浏览器内实例

沙箱在 Pyodide（单线程 WebAssembly）中运行真实的 ErisPulse 实例：

- 可用：模块生命周期、命令、事件处理、`event.reply`、config 读写；KV 存储为内存实现
- 不可用：SQL/ORM/事务、原生线程、文件监视热重载、端口监听（Dashboard 无法运行，由实例控制台代替）

## 项目结构

```
AIBuilder/
├── index.html              # 页面入口
├── CNAME                   # builder.erisdev.com
├── assets/
│   ├── css/
│   │   ├── base.css        # 主题变量（亮 / 暗 / OLED）
│   │   └── builder.css     # 组件样式与移动端适配
│   ├── js/
│   │   ├── app.js          # 入口初始化
│   │   ├── builder.js      # 对话、工具调用、会话、ZIP
│   │   ├── sandbox.js      # 实例管理器（状态机、超时保护）
│   │   ├── sandbox-worker.js # Pyodide Worker（框架引导、MockAdapter、热重载）
│   │   ├── icons.js        # 内联 SVG 图标
│   │   ├── mcp.js          # MCP 客户端
│   │   ├── config.js       # 站点配置与默认设置
│   │   ├── i18n.js         # 多语言文案
│   │   ├── state.js        # 设置持久化
│   │   └── notify.js       # 提示工具
│   └── vendor/pyodide/     # 自托管 Pyodide 运行时
└── README.md
```

## 技术栈

原生 JavaScript（ES6 Modules），无构建步骤 · [Pyodide](https://pyodide.org/)（浏览器内 Python）· [Marked.js](https://marked.js.org/) · [Prism.js](https://prismjs.com/) · [JSZip](https://stuk.github.io/jszip/) · 内联 SVG 图标 · 界面语言：zh-CN / en / zh-TW / ja / ru

## 许可证

[MIT License](LICENSE)
