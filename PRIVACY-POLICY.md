# QA-Ai-Assistant — Privacy Policy / Политика конфиденциальности

Last updated / Дата обновления: 19 December 2026 / 19 декабря 2026 г.

## English

QA-Ai-Assistant is an open-source browser extension (Manifest V3) that provides an AI assistant and browser automation agent in the browser side panel. This policy explains what data the extension processes and how it is handled.

### Short version

- The developer of QA-Ai-Assistant does not collect, receive, sell, or share your personal data.
- QA-Ai-Assistant has no backend server and includes no analytics, telemetry, tracking, or advertising.
- Requests to AI models, and the page content needed for a task, are sent directly from your browser to the AI provider that you configure. The developer never receives them.
- API keys, settings, chat history, recorded steps, and other extension data are stored locally in your browser profile.
- No data is sent to third parties by the extension itself, except to the AI provider you explicitly choose (or to a local model running on your computer).

### What is stored locally

The extension stores the following in your browser's local extension storage (and IndexedDB where applicable):

- your settings, interface language, theme, and optional permissions state;
- the AI providers, model names, server URLs, and API keys you add;
- conversations, saved prompts, recorded test-case steps, page snapshots needed for the chat, and related metadata;
- temporary data needed for an active task or export.

This data stays in your browser profile on your device. You can remove it by deleting conversations/items in the extension or by removing the extension from your browser. The developer has no access to it.

### When data leaves your browser

When you send a message, ask about a page, use voice input, or run an agent task, the extension sends the necessary prompt, page content, conversation context, and (if you use voice input) the recorded audio fragment directly to the AI provider or endpoint you have selected. This may include cloud providers such as OpenAI, Anthropic, Google Gemini, or OpenRouter, or a local server such as Ollama or LM Studio running on your machine.

The provider's own privacy policy and terms apply to its processing of that data. The developer of QA-Ai-Assistant does not operate or control those providers and does not receive a copy of the data. If you use a custom server URL, the data is sent to the server you specified.

### Permissions and why they are needed

- **Host permissions (`<all_urls>`), `scripting`, `webNavigation`, `tabs`** — to read and interact with the pages you ask the agent to work with, track navigation, and manage tabs.
- **`debugger`** — to automate page actions (reading page structure, clicking, typing, navigating, attachments) through the browser's DevTools Protocol only while performing a task for you.
- **`sidePanel`** — to display the assistant in the browser sidebar.
- **`storage`, `unlimitedStorage`** — to keep your settings, conversations, recorded steps, and related data locally.
- **`alarms`, `offscreen`, `contextMenus`** — to keep long-running tasks alive, prepare downloadable files locally, and add the "Ask QA-Ai-Assistant about this" context-menu item.
- **Optional permissions** (`tabGroups`, `notifications`, `downloads`, `downloads.open`) — requested only when you enable the corresponding feature.
- **Microphone** — requested by the browser only when you start voice input; the audio is sent to the AI provider/model you selected for processing.

### What we do not do

- No analytics, telemetry, tracking pixels, advertising, or fingerprinting.
- No selling, renting, or sharing of personal data.
- No remote code loading: all JavaScript is included in the extension package.
- No collection of browsing history for the developer.

### Children's privacy

The extension is not directed at children and the developer does not knowingly collect any personal information from anyone.

### Changes to this policy

Any updates to this policy will be published at this URL with a new "Last updated" date.

### Contact

For questions about this policy, open an issue in the project repository: https://github.com/koszkv/QA-Ai-Assistant (once the repository is populated) or use the support contact listed on the extension's store page.

---

## Русский

QA-Ai-Assistant — открытое браузерное расширение (Manifest V3), которое предоставляет ИИ-ассистента и агента для автоматизации действий в браузере в боковой панели. Настоящая политика описывает, какие данные обрабатывает расширение и как они используются.

### Коротко

- Разработчик QA-Ai-Assistant не собирает, не получает, не продаёт и не передаёт ваши персональные данные.
- У QA-Ai-Assistant нет собственного сервера; в расширении нет аналитики, телеметрии, трекинга и рекламы.
- Запросы к ИИ-моделям и необходимые для задачи данные страницы отправляются напрямую из вашего браузера выбранному вами провайдеру ИИ. Разработчик их не получает.
- API-ключи, настройки, история чатов, записанные шаги и другие данные расширения хранятся локально в профиле вашего браузера.
- Расширение не передаёт данные третьим лицам само по себе — только выбранному вами провайдеру ИИ (или локальной модели на вашем компьютере).

### Какие данные хранятся локально

Расширение хранит в локальном хранилище браузера (и IndexedDB, где применимо):

- настройки, язык интерфейса, тему и состояние необязательных разрешений;
- добавленных вами провайдеров ИИ, названия моделей, адреса серверов и API-ключи;
- переписку, сохранённые промпты, записанные шаги тест-кейсов, снимки страниц, необходимые для чата, и связанные метаданные;
- временные данные, нужные для активной задачи или экспорта.

Эти данные остаются в профиле вашего браузера на вашем устройстве. Их можно удалить, удалив переписку/элементы в расширении или удалив само расширение из браузера. У разработчика нет к ним доступа.

### Когда данные покидают браузер

Когда вы отправляете сообщение, задаёте вопрос о странице, используете голосовой ввод или запускаете задачу агента, расширение отправляет необходимый промпт, содержимое страницы, контекст переписки и (при голосовом вводе) записанный аудиофрагмент напрямую выбранному вами провайдеру ИИ или endpoint. Это может быть облачный провайдер (OpenAI, Anthropic, Google Gemini, OpenRouter и т. п.) или локальный сервер вроде Ollama или LM Studio на вашем компьютере.

К обработке этих данных применяются политика конфиденциальности и условия выбранного вами провайдера. Разработчик QA-Ai-Assistant не управляет этими провайдерами, не получает копию данных и не имеет к ним доступа. Если вы указали собственный URL сервера, данные отправляются на указанный вами сервер.

### Разрешения и зачем они нужны

- **Доступ к сайтам (`<all_urls>`), `scripting`, `webNavigation`, `tabs`** — чтобы читать и обрабатывать страницы, с которыми вы попросили работать агента, отслеживать навигацию и управлять вкладками.
- **`debugger`** — чтобы выполнять действия на странице (читать структуру страницы, нажимать элементы, вводить текст, переходить по ссылкам, работать с вложениями) через DevTools Protocol браузера только во время выполнения вашей задачи.
- **`sidePanel`** — для отображения ассистента в боковой панели.
- **`storage`, `unlimitedStorage`** — для локального хранения настроек, переписки, записанных шагов и связанных данных.
- **`alarms`, `offscreen`, `contextMenus`** — для поддержания длительных задач, локальной подготовки скачиваемых файлов и пункта контекстного меню «Спросить QA-Ai-Assistant об этом».
- **Необязательные разрешения** (`tabGroups`, `notifications`, `downloads`, `downloads.open`) — запрашиваются только при включении соответствующей функции.
- **Микрофон** — браузер запрашивает доступ только при запуске голосового ввода; аудио отправляется выбранному вами провайдеру/модели для обработки.

### Чего мы не делаем

- Нет аналитики, телеметрии, трекинговых пикселей, рекламы и фингерпринтинга.
- Нет продажи, аренды или передачи персональных данных.
- Нет загрузки удалённого кода: весь JavaScript включён в пакет расширения.
- Разработчик не собирает историю просмотров.

### Конфиденциальность детей

Расширение не адресовано детям, и разработчик сознательно не собирает персональные данные ни от кого.

### Изменения политики

Обновления политики публикуются по этому же URL с новой датой «Дата обновления».

### Контакты

Вопросы по политике: создайте issue в репозитории проекта https://github.com/koszkv/QA-Ai-Assistant (после наполнения репозитория) или используйте контакт поддержки, указанный на странице расширения в магазине.
