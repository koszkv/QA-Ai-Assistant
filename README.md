# QA-Ai-Assistant

An open-source AI assistant and browser automation agent that lives in your browser's side panel, next to the page you are working with.

**Version:** 0.4.0 · **Manifest:** V3 · **License:** Apache-2.0

- [English](#english)
- [Русский](#русский)
- [Privacy Policy / Политика конфиденциальности](PRIVACY-POLICY.md)

---

## Screenshots

| Side panel — Русский | Side panel — English |
| --- | --- |
| ![Side panel, Russian](docs/screenshots/panel-ru.png) | ![Side panel, English](docs/screenshots/panel-en.png) |

![Settings, English](docs/screenshots/settings-en.png)

| Settings + side panel — English | Settings + side panel — Русский |
| --- | --- |
| ![Settings and side panel, English](docs/screenshots/settings-panel-en.png) | ![Настройки и боковая панель, русский](docs/screenshots/settings-panel-ru.png) |

---

## English

### What it is

QA-Ai-Assistant is a browser extension (Manifest V3) for QA engineers, testers and developers. It opens in the side panel and can:

- chat with the AI provider or local model you configure (OpenAI, Anthropic, Google Gemini, OpenRouter, Ollama, LM Studio and other OpenAI-compatible endpoints);
- read the current page and answer questions about it;
- run browser automation tasks: click, type, navigate, work with tabs, extract page data and record steps as test cases;
- accept voice input through your browser microphone;
- keep conversations, prompts and recorded steps locally in your browser profile;
- work in English, Russian, Simplified Chinese and Traditional Chinese.

### Install (developer / unpacked build)

1. Download the release archive `QA-Ai-Assistant-0.4.0-opera.zip` from the [Releases](../../releases) page and unpack it, or use the files in this repository directly.
2. Open your Chromium-based browser:
   - **Opera:** `opera://extensions` → enable *Developer mode* → *Load unpacked* → select the unpacked folder.
   - **Chrome:** `chrome://extensions` → enable *Developer mode* → *Load unpacked*.
   - **Edge:** `edge://extensions` → enable *Developer mode* → *Load unpacked*.
3. The `manifest.json` must be in the root of the selected folder.
4. Open the assistant with the toolbar button or `Alt+Shift+N`, then add an AI provider and API key in Settings.

### Repository contents and source code

This repository hosts the **production build** of the extension (the same files that are packed into the release archive): `manifest.json`, `background.js`, `chunks/`, `assets/`, `_locales/`, HTML pages, icons and brand assets.

The extension is written in TypeScript and bundled with the WXT / Vite toolchain. The extension ships no remote code: all JavaScript is included in the package. The unminified source tree and build instructions are maintained separately from this distribution repository and are provided to store reviewers and to anyone else on request — open an issue at <https://github.com/koszkv/QA-Ai-Assistant/issues> and the sources plus build steps will be shared.

### Privacy

QA-Ai-Assistant has no backend server, no analytics and no telemetry. Settings, API keys, conversations and recorded steps stay in your browser profile. Requests go directly from your browser to the AI provider you choose.

Full text: [PRIVACY-POLICY.md](PRIVACY-POLICY.md) · published page: <https://koszkv.github.io/QA-Ai-Assistant/PRIVACY-POLICY.html>

### Permissions

| Permission | Why it is needed |
| --- | --- |
| `<all_urls>`, `scripting`, `webNavigation`, `tabs` | Read and interact with pages you ask the agent to work with, track navigation, manage tabs |
| `debugger` | Page automation (DOM reading, clicks, typing, navigation, attachments) via the DevTools Protocol only while a task runs |
| `sidePanel` | Show the assistant in the browser sidebar |
| `storage`, `unlimitedStorage` | Store settings, conversations, recorded steps and related data locally |
| `alarms`, `offscreen`, `contextMenus` | Keep long-running tasks alive, prepare downloads locally, add the "Ask QA-Ai-Assistant about this" context menu |
| Optional: `tabGroups`, `notifications`, `downloads`, `downloads.open` | Requested only when you enable the matching feature |
| Microphone | Requested by the browser only when you start voice input |

### Credits and license

Licensed under the [Apache License 2.0](LICENSE). QA-Ai-Assistant is based on [Nanobrowser](https://github.com/nanobrowser/nanobrowser) (Apache-2.0); see [NOTICE](NOTICE).

---

## Русский

### Что это

QA-Ai-Assistant — расширение для браузера (Manifest V3) для QA-инженеров, тестировщиков и разработчиков. Открывается в боковой панели и умеет:

- общаться с выбранным AI-провайдером или локальной моделью (OpenAI, Anthropic, Google Gemini, OpenRouter, Ollama, LM Studio и другие OpenAI-совместимые серверы);
- читать текущую страницу и отвечать на вопросы по ней;
- выполнять задачи автоматизации: клики, ввод текста, переходы, работа с вкладками, извлечение данных со страницы и запись шагов как тест-кейсов;
- принимать голосовой ввод через микрофон браузера;
- хранить диалоги, промпты и записанные шаги локально в профиле браузера;
- работать на английском, русском, упрощённом и традиционном китайском языках.

### Установка (сборка для разработчиков)

1. Скачайте архив релиза `QA-Ai-Assistant-0.4.0-opera.zip` со страницы [Releases](../../releases) и распакуйте его — либо используйте файлы этого репозитория напрямую.
2. Откройте браузер на Chromium:
   - **Opera:** `opera://extensions` → включите *Режим разработчика* → *Загрузить распакованное расширение* → выберите папку.
   - **Chrome:** `chrome://extensions` → включите *Режим разработчика* → *Загрузить распакованное расширение*.
   - **Edge:** `edge://extensions` → включите *Режим разработчика* → *Загрузить распакованное расширение*.
3. `manifest.json` должен лежать в корне выбранной папки.
4. Откройте помощника кнопкой на панели или сочетанием `Alt+Shift+N`, затем добавьте AI-провайдера и API-ключ в настройках.

### Содержимое репозитория и исходный код

В репозитории размещена **релизная сборка** расширения (те же файлы, что упакованы в архив релиза): `manifest.json`, `background.js`, `chunks/`, `assets/`, `_locales/`, HTML-страницы, иконки и фирменная графика.

Расширение написано на TypeScript и собирается инструментарием WXT / Vite. Удалённый код не загружается: весь JavaScript уже включён в пакет. Неминифицированное дерево исходников и инструкция по сборке хранятся отдельно от этого дистрибутивного репозитория и предоставляются проверяющим магазинов и всем желающим по запросу — создайте issue на <https://github.com/koszkv/QA-Ai-Assistant/issues>, и исходники вместе с шагами сборки будут переданы.

### Конфиденциальность

У QA-Ai-Assistant нет собственного сервера, аналитики и телеметрии. Настройки, API-ключи, переписка и записанные шаги остаются в профиле вашего браузера. Запросы идут напрямую от вашего браузера к выбранному вами AI-провайдеру.

Полный текст: [PRIVACY-POLICY.md](PRIVACY-POLICY.md) · опубликованная версия: <https://koszkv.github.io/QA-Ai-Assistant/PRIVACY-POLICY.html>

### Разрешения

| Разрешение | Зачем нужно |
| --- | --- |
| `<all_urls>`, `scripting`, `webNavigation`, `tabs` | Читать страницы, с которыми вы просите работать агента, взаимодействовать с ними, отслеживать навигацию и управлять вкладками |
| `debugger` | Автоматизация страницы (чтение DOM, клики, ввод, переходы, вложения) через DevTools Protocol только во время выполнения задачи |
| `sidePanel` | Показ помощника в боковой панели браузера |
| `storage`, `unlimitedStorage` | Локальное хранение настроек, диалогов, записанных шагов и связанных данных |
| `alarms`, `offscreen`, `contextMenus` | Поддержка длительных задач, локальная подготовка скачиваемых файлов, пункт меню «Спросить QA-Ai-Assistant об этом» |
| Опционально: `tabGroups`, `notifications`, `downloads`, `downloads.open` | Запрашиваются только при включении соответствующей функции |
| Микрофон | Браузер запрашивает доступ только при запуске голосового ввода |

### Благодарности и лицензия

Распространяется по [Apache License 2.0](LICENSE). QA-Ai-Assistant основан на [Nanobrowser](https://github.com/nanobrowser/nanobrowser) (Apache-2.0); см. [NOTICE](NOTICE).
