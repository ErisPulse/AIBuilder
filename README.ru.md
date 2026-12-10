[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

<div align="center">

<img src="https://raw.githubusercontent.com/ErisPulse/ErisPulse/main/.github/assets/ErisPulseLogo.png" width="180" alt="AIBuilder" />

# AIBuilder

**Генератор модулей ErisPulse из естественного языка**

<p>
  <a href="https://github.com/ErisPulse/AIBuilder/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License"></a>
  <img src="https://raw.githubusercontent.com/ErisPulse/.github/main/assets/badges/official.svg" alt="ErisPulse">
</p>

</div>

---

Генерирует исходный код модулей/адаптеров ErisPulse из требований на естественном языке через OpenAI-совместимый API. Документация запрашивается в реальном времени с ErisPulse MCP Server (`mcp.erisdev.com`); сгенерированный код выполняется в экземпляре ErisPulse внутри браузера (Pyodide/WebAssembly) и упаковывается в ZIP для скачивания.

## Онлайн

[builder.erisdev.com](https://builder.erisdev.com) — развёртывание этого репозитория на GitHub Pages (`CNAME`).

## Локальный запуск

Полностью статический сайт, без шага сборки. Для ES Modules нужен HTTP-сервер (`file://` не работает):

```bash
git clone https://github.com/ErisPulse/AIBuilder.git
cd AIBuilder
python -m http.server 8000
# откройте http://localhost:8000 в браузере
```

- При первом запуске скачиваются среда выполнения Pyodide и зависимости (~20–40 МБ), далее используется кэш браузера
- Адрес API / ключ / имя модели задаются в мастере настройки; ключи по умолчанию хранятся в localStorage (можно отключить)

## Экземпляр в браузере

Песочница запускает настоящий экземпляр ErisPulse под Pyodide (однопоточный WebAssembly):

- Работает: жизненный цикл модулей, команды, обработка событий, `event.reply`, чтение/запись config; KV-хранилище реализовано в памяти
- Недоступно: SQL/ORM/транзакции, нативные потоки, горячая перезагрузка по наблюдению за файлами, прослушивание портов (Dashboard не запускается; его заменяет консоль экземпляра)

## Структура

```
AIBuilder/
├── index.html              # точка входа страницы
├── CNAME                   # builder.erisdev.com
├── assets/
│   ├── css/
│   │   ├── base.css        # переменные тем (светлая / тёмная / OLED)
│   │   └── builder.css     # стили компонентов, мобильная вёрстка
│   ├── js/
│   │   ├── app.js          # инициализация
│   │   ├── builder.js      # чат, вызовы инструментов, сессии, ZIP
│   │   ├── sandbox.js      # менеджер экземпляра (конечный автомат, таймауты)
│   │   ├── sandbox-worker.js # Pyodide Worker (запуск фреймворка, MockAdapter, горячая перезагрузка)
│   │   ├── icons.js        # встроенные SVG-иконки
│   │   ├── mcp.js          # MCP-клиент
│   │   ├── config.js       # конфигурация сайта и значения по умолчанию
│   │   ├── i18n.js         # переводы интерфейса
│   │   ├── state.js        # сохранение настроек
│   │   └── notify.js       # уведомления
│   └── vendor/pyodide/     # самостоятельно размещённая среда Pyodide
└── README.md
```

## Технологии

Vanilla JavaScript (ES6 Modules), без сборки · [Pyodide](https://pyodide.org/) (Python в браузере) · [Marked.js](https://marked.js.org/) · [Prism.js](https://prismjs.com/) · [JSZip](https://stuk.github.io/jszip/) · встроенные SVG-иконки · языки интерфейса: zh-CN / en / zh-TW / ja / ru

## Лицензия

[MIT License](LICENSE)
