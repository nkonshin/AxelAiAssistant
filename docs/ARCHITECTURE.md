# Архитектура проекта — AI Interview Assistant

## Обзор

AI Interview Assistant — невидимый ассистент для технических собеседований на macOS. Приложение в реальном времени слушает аудио собеседования, транскрибирует речь, автоматически детектирует вопросы интервьюера и генерирует подсказки-ответы в невидимом overlay поверх экрана.

Ключевая особенность — overlay **невидим при демонстрации экрана** в Zoom, Google Meet и Microsoft Teams.

---

## Технологический стек

### Python Backend

| Технология | Версия | Назначение |
|---|---|---|
| **Python** | 3.11+ | Основной язык бэкенда |
| **FastAPI** | 0.115+ | HTTP API + SSE стриминг |
| **uvicorn** | 0.34+ | ASGI сервер |
| **sse-starlette** | 2.2+ | Server-Sent Events для стриминга ответов |
| **sounddevice** | 0.5+ | Захват аудио с микрофона и BlackHole |
| **numpy** | 2.2+ | Обработка аудио-буферов, ресемплинг |
| **janus** | 2.0+ | Thread-safe очереди (связь sounddevice callbacks с asyncio) |
| **websockets** | 14.2+ | WebSocket клиент для Deepgram API |
| **openai** | 1.59+ | GPT-4o / GPT-4o-mini стриминг |
| **Pillow** | 11.1+ | Захват скриншотов экрана |
| **pywhispercpp** | 1.4+ | Локальная Whisper-транскрипция (whisper.cpp, Metal GPU) |
| **python-dotenv** | 1.0+ | Загрузка переменных окружения |

### Electron Overlay

| Технология | Версия | Назначение |
|---|---|---|
| **Electron** | 28+ | Десктопное приложение с нативным API |
| **React** | 18.3 | UI компоненты |
| **TypeScript** | 5.6 | Типизация |
| **Tailwind CSS** | 3.4 | Утилитарные стили |
| **electron-vite** | 2.3 | Сборка Electron + Vite |
| **react-markdown** | 9.0 | Рендеринг Markdown в ответах |
| **react-syntax-highlighter** | 15.5 | Подсветка синтаксиса в блоках кода |
| **remark-gfm** | 4.0 | GitHub Flavored Markdown |
| **DM Sans** | (Google Fonts) | Основной UI-шрифт |
| **JetBrains Mono** | (Google Fonts) | Шрифт для кода |

### Внешние сервисы

| Сервис | Назначение |
|---|---|
| **Deepgram Nova-3** | Real-time транскрипция через WebSocket (русский язык) |
| **whisper.cpp (pywhispercpp)** | Локальная транскрипция через GGML-модели (Metal GPU) |
| **OpenAI GPT-4o** | Генерация ответов + анализ скриншотов (Vision) |
| **OpenAI GPT-4o-mini** | Быстрые ответы на простые вопросы |
| **Claude Opus/Sonnet/Haiku** | Альтернативный LLM через CLIProxyAPI (Max подписка) |
| **CLIProxyAPI** | Прокси для Claude Max подписки → OpenAI-совместимый endpoint |

### Системные зависимости (macOS)

| Компонент | Назначение |
|---|---|
| **BlackHole 2ch** | Виртуальный аудио-драйвер для захвата системного звука |
| **portaudio** | Бэкенд для библиотеки sounddevice |

---

## Архитектура системы

```
┌─────────────────────────────────────────────────────────┐
│                 Electron (Overlay UI)                     │
│                                                           │
│   React + TypeScript + Tailwind CSS                       │
│   setContentProtection(true) — невидим при screen share   │
│   Transparent, frameless, always-on-top                   │
│   Click-through: опционально (вкл. в настройках)         │
│                                                           │
│   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐ │
│   │ TopBar   │ │InputBar  │ │ Answer   │ │ Settings  │ │
│   │(drag,    │ │(ручной   │ │  View    │ │  Panel    │ │
│   │ кнопки,  │ │ ввод     │ │(markdown,│ │(тоглы,    │ │
│   │ меню)    │ │ вопроса) │ │ стриминг)│ │ слайдер)  │ │
│   └──────────┘ └──────────┘ └──────────┘ └───────────┘ │
│                              ┌──────────┐               │
│                              │AnswerNav │               │
│                              │(история) │               │
│                              └──────────┘               │
└───────────┬─────────────────────────┬────────────────────┘
            │ SSE (события)           │ HTTP (команды)
            ▼                         ▼
┌─────────────────────────────────────────────────────────┐
│                Python Backend (FastAPI)                    │
│                localhost:8765                              │
│                                                           │
│   ┌──────────────┐    ┌──────────────┐    ┌────────────┐ │
│   │ AudioCapture │───▶│ Transcription│───▶│  Question  │ │
│   │              │    │  (Deepgram)  │    │  Detector  │ │
│   │ Mic ──── Q1  │    │  WebSocket   │    │ Heuristics │ │
│   │ BH  ──── Q2  │    │  Nova-3 RU   │    │ + Debounce │ │
│   └──────────────┘    └──────────────┘    └─────┬──────┘ │
│                                                  │        │
│   ┌──────────────┐    ┌──────────────┐    ┌─────▼──────┐ │
│   │  Screenshot  │    │   Context    │    │    LLM     │ │
│   │   Capture    │───▶│   Manager    │◀──▶│   Client   │ │
│   │   (Pillow)   │    │  (History)   │    │(GPT-4o SSE)│ │
│   └──────────────┘    └──────────────┘    └────────────┘ │
└─────────────────────────────────────────────────────────┘
```

---

## Поток данных (Pipeline)

### Основной pipeline: аудио → ответ

```
1. AudioCapture
   ├── Микрофон (Built-in) ──▶ mic_queue
   └── BlackHole 2ch ────────▶ system_queue

2. audio_to_deepgram() [2 корутины]
   ├── mic_queue ────▶ DeepgramTranscriber (mic)
   └── system_queue ─▶ DeepgramTranscriber (system)

3. DeepgramTranscriber._receive_loop()
   ├── speech_final ──▶ on_transcript() ──▶ QuestionDetector.add_transcript()
   └── UtteranceEnd ──▶ on_utterance_end() ──▶ QuestionDetector.on_utterance_end()

4. QuestionDetector._trigger()
   └──▶ on_question_detected()

5. _generate_answer() [asyncio.Task]
   ├── LLMClient.generate_answer() [streaming]
   │   └── Каждый chunk ──▶ emit_event("ai_answer_chunk")
   └── emit_event("ai_answer_end")

6. SSE ──▶ EventSource в React ──▶ AnswerView
```

### Pipeline ручного вопроса

```
1. Пользователь вводит текст в InputBar
2. HTTP POST /ask {question: "..."}
3. on_question_detected(question)
4. LLMClient.generate_answer() [streaming]
5. SSE ──▶ AnswerView
```

### Pipeline скриншота

```
1. Горячая клавиша Cmd+Shift+S или кнопка в TopBar
2. HTTP POST /screenshot
3. ScreenshotCapture.capture_full_screen() → base64 JPEG
4. LLMClient.generate_answer(screenshot_b64=...) → GPT-4o Vision
5. SSE streaming → AnswerView
```

---

## Ключевые модули бэкенда

### `audio_capture.py` — Захват аудио

- Два параллельных `sounddevice.InputStream`: микрофон + BlackHole
- **Thread-safe очереди через `janus.Queue`** — sounddevice callbacks выполняются в C-потоке, а не в asyncio event loop. Прямой `asyncio.Queue.put_nowait()` из callback-а — race condition. janus предоставляет `sync_q` (для callback) и `async_q` (для корутин)
- Автоматический поиск устройств по имени ("MacBook", "Built-in", "BlackHole")
- Ресемплинг через numpy если нативная частота устройства != 16kHz
- Формат: 16kHz, mono, int16 (PCM) — требование Deepgram

### `transcription.py` — Deepgram WebSocket

- Прямое подключение к `wss://api.deepgram.com/v1/listen` через websockets
- Модель Nova-3 с русским языком (`language=ru`)
- `interim_results=true` — промежуточные результаты для отзывчивости UI
- `endpointing=300` — 300мс тишины = конец фразы
- `utterance_end_ms=1000` — 1с тишины = конец высказывания (триггер для детектора)
- **Auto-reconnect** с exponential backoff (до 5 попыток) при обрыве соединения

### `transcription_whisper.py` — Локальная Whisper-транскрипция (pywhispercpp)

Альтернативный транскрипционный движок без облачных API:

- **Движок**: whisper.cpp через pywhispercpp — нативная поддержка Metal GPU на Apple Silicon
- **Формат моделей**: GGML (`.bin` файлы)
- **Поиск моделей** (по приоритету):
  1. `~/.axel-assistant/models/ggml-<name>.bin` — явно скопированные
  2. `~/Library/Application Support/superwhisper/ggml-<name>.bin` — из Superwhisper
  3. Auto-download по имени модели через pywhispercpp
- **Глобальный кэш**: модели загружаются один раз и хранятся в `_model_cache`
- **Concurrent-safe загрузка**: `asyncio.Event` предотвращает параллельную загрузку одной модели
- **VAD**: простой energy-based (RMS threshold) — определяет паузы в речи для `on_utterance_end`
- **Буферизация**: аудио-чанки (100мс int16 PCM 16kHz) накапливаются, транскрибируются пачками
- **Статусы модели**: ready / loading / error / available / not_downloaded
- Переключение провайдера через UI: Settings → Transcription → Whisper/Deepgram

### `question_detector.py` — Детекция вопросов

Четыре способа инициировать ответ:

1. **По паузе** (основная): `UtteranceEnd` от Deepgram + последняя фраза от системного аудио
2. **По контенту**: фраза заканчивается на `?` или начинается с вопросительных слов
3. **По горячей клавише**: Cmd+Shift+A — принудительный триггер
4. **Ручной ввод**: POST /ask — пользователь вводит вопрос текстом через InputBar

**Debounce 2 секунды** — защита от двойного срабатывания при медленной речи.

### `llm_client.py` — Мульти-провайдер LLM

Поддерживает два провайдера, переключаемых на лету через UI настроек:

**OpenAI** (API ключ):
- Модели: `gpt-4o-mini` (быстрые ответы), `gpt-4o` (код, Vision)
- Прямое подключение через `AsyncOpenAI`

**Claude** (Max подписка через CLIProxyAPI):
- Модели: Sonnet 4, Opus 4, Haiku 4.5
- Подключение через `AsyncOpenAI(base_url="http://localhost:8317/v1")` — CLIProxyAPI выставляет OpenAI-совместимый эндпоинт, за которым стоит OAuth-токен Max подписки
- При скриншоте — автоматически Sonnet 4 (лучший баланс скорости и vision)

Общее:
- Потоковая генерация (`stream=True`)
- Скользящее окно контекста — последние 5 обменов (вопрос + ответ)
- System prompt из `profile.md` + `job_description.md`
- Метод `set_provider(provider, model)` для переключения без перезапуска
- Метод `reload_system_prompt()` — перестройка промпта после обновления profile/job файлов
- Метод `format_document(raw_text, pdf_b64, doc_type)` — обработка загруженных файлов через LLM (не streaming)
- Эндпоинты: `GET /settings/llm` (текущие настройки), `POST /settings/llm` (смена провайдера/модели)

### `file_parser.py` — Парсинг документов (DOC/DOCX)

Извлечение текста из загруженных файлов для обработки через LLM:
- **DOCX**: `python-docx` (`Document(BytesIO(bytes))` → join paragraphs)
- **DOC**: macOS встроенный `textutil -convert txt -stdout` (0 внешних зависимостей)
- **PDF**: не парсится локально — отправляется напрямую в LLM как base64

### `context_manager.py` — Управление контекстом

- Полная история транскрипции для справки
- Скользящее окно последних 5 обменов для LLM
- Каждый обмен: вопрос + ответ + timestamp + источник (audio/screenshot)

---

## UI компоненты (React)

### Дизайн-система

- **Стиль**: тёмный glassmorphism — `rgba(10, 10, 14, 0.92)` с `backdrop-filter: blur(24px)`
- **Шрифт**: DM Sans (Google Fonts) для UI, JetBrains Mono для кода
- **Акценты**: amber `#f5a623` (основной), blue `#0a84ff` (действия), green `#30d158` (запись), red `#ff453a` (опасность)
- **CSS-переменные**: вся цветовая схема через `--bg-*`, `--text-*`, `--accent-*`, `--border-*`
- **Анимации**: CSS transitions для тоглов, пульсирующие точки записи, мигающий курсор стриминга

### Компоненты

| Компонент | Описание |
|---|---|
| **TopBar** | Drag-зона, waveform-лого со статусом подключения, анимированные точки записи, кнопки "Спросить" и "Скриншот" с хоткей-метками, гамбургер-меню |
| **InputBar** | Текстовое поле для ручного ввода вопросов, кнопка "Получить ответ", отправка через POST /ask |
| **AnswerView** | Основная область: вопрос в amber-заголовке, markdown-ответ с syntax highlighting (Prism oneDark), мигающий курсор во время стриминга, empty state с подсказкой |
| **AnswerNav** | Нижняя панель навигации: кнопки prev/next с kbd-метками, счётчик "N/M", кнопка копирования |
| **SettingsPanel** | Полноэкранный slide-in overlay: тогл записи, слайдер прозрачности, тоглы автоответов и click-through, раскрывающийся список горячих клавиш, кнопка "Закрыть приложение" |

### Навигация по истории ответов

Все пары вопрос+ответ хранятся в массиве `answers: AnswerEntry[]` в хуке `useSSE`:

```typescript
interface AnswerEntry {
  question: string
  answer: string
  isComplete: boolean
}
```

- **Cmd+Left** / **Cmd+Right** — переключение между ответами (глобальные хоткеи)
- **Кнопки в AnswerNav** — то же через UI
- При появлении нового ответа — автоматический переход к нему

---

## Stealth-фичи Electron

| Фича | API | Эффект |
|---|---|---|
| Невидимость при screen share | `setContentProtection(true)` | Окно не захватывается при демонстрации экрана |
| Поверх всех окон | `setAlwaysOnTop(true, "screen-saver")` | Выше даже fullscreen-приложений |
| Click-through (опция) | `setIgnoreMouseEvents(true, {forward: true})` | Клики проходят сквозь overlay (включается в настройках) |
| Нет иконки в Dock | `app.dock.hide()` | Незаметно в панели приложений |
| Нет в taskbar | `skipTaskbar: true` | Не отображается в переключателе окон |
| Все рабочие столы | `setVisibleOnAllWorkspaces(true)` | Виден на всех Spaces и в fullscreen |
| Прозрачное окно | `transparent: true, frame: false` | Безрамочное, с контролируемой прозрачностью |
| Обфускация имени | `app.setName("System Helper")` | В Activity Monitor выглядит как системный процесс |

### Click-through

По умолчанию окно **интерактивное** — перетаскивается, кликается, скроллится. Режим "клики сквозь окно" включается в настройках. При открытии SettingsPanel click-through **временно отключается** для взаимодействия с панелью.

---

## Горячие клавиши

| Комбинация | Действие |
|---|---|
| `Cmd+Shift+\` | Показать / скрыть overlay |
| `Cmd+Shift+M` | Начать / остановить запись |
| `Cmd+Shift+A` | Принудительная генерация ответа |
| `Cmd+Shift+S` | Скриншот → анализ GPT-4o Vision |
| `Cmd+Shift+C` | Скопировать текущий ответ |
| `Cmd+Shift+Up` | Увеличить прозрачность (+10%) |
| `Cmd+Shift+Down` | Уменьшить прозрачность (-10%) |
| `Cmd+Left` | Предыдущий ответ в истории |
| `Cmd+Right` | Следующий ответ в истории |

Все горячие клавиши работают глобально — даже когда Zoom/Meet в фокусе.

---

## IPC (Electron main ↔ renderer)

| Канал | Направление | Описание |
|---|---|---|
| `set-ignore-mouse` | renderer → main | Переключение click-through |
| `copy-to-clipboard` | renderer → main | Копирование текста в буфер обмена |
| `hotkey-action` | main → renderer | Пересылка действий (copy, prev-answer, next-answer) |
| `quit-app` | renderer → main | Закрытие приложения |
| `set-opacity` | renderer → main | Изменение прозрачности окна (0.2 – 1.0) |
| `set-click-through` | renderer → main | Вкл/выкл click-through из настроек |

---

## SSE события (бэкенд → фронтенд)

| Событие | Данные | Описание |
|---|---|---|
| `transcript` | `{source, speaker, text}` | Транскрипция в реальном времени |
| `question_detected` | `{text}` | Обнаружен вопрос интервьюера |
| `ai_answer_start` | `{question, id}` | Начало генерации ответа |
| `ai_answer_chunk` | `{text, id}` | Фрагмент ответа (streaming) |
| `ai_answer_end` | `{full_answer, id}` | Генерация завершена |
| `status` | `{type, message}` | Статусы: recording, stopped, error, loading, model_ready |
| `ping` | `""` | Keepalive каждые 30с |

---

## HTTP API

| Метод | Endpoint | Описание |
|---|---|---|
| `GET` | `/health` | Проверка работоспособности бэкенда |
| `GET` | `/stream` | SSE стрим событий |
| `GET` | `/transcript` | Полный лог транскрипции |
| `GET` | `/status` | Текущее состояние (запись, ключи, счётчики) |
| `POST` | `/start` | Начать запись и транскрипцию |
| `POST` | `/stop` | Остановить запись |
| `POST` | `/screenshot` | Скриншот + анализ AI |
| `POST` | `/force-answer` | Принудительная генерация ответа по буферу транскрипции |
| `POST` | `/ask` | Ручной ввод текстового вопроса (`{question: "..."}`) |
| `GET` | `/settings/profile` | Получить текст профиля кандидата |
| `POST` | `/settings/profile` | Сохранить профиль кандидата (`{content: "..."}`) |
| `POST` | `/settings/profile/upload` | Загрузить резюме (PDF/DOC/DOCX) → LLM → profile.md |
| `GET` | `/settings/job` | Получить описание вакансии |
| `POST` | `/settings/job` | Сохранить описание вакансии (`{content: "..."}`) |
| `POST` | `/settings/job/upload` | Загрузить описание вакансии (PDF/DOC/DOCX) → LLM → job_description.md |
| `GET` | `/settings/llm` | Текущие настройки LLM (провайдер, модель) |
| `POST` | `/settings/llm` | Сменить LLM провайдер/модель |
| `GET` | `/settings/transcription` | Настройки транскрипции (провайдер, модель Whisper, статус) |
| `POST` | `/settings/transcription` | Сменить транскрипционный провайдер (Deepgram/Whisper) |

---

## Управление процессами

### Electron → Python Backend

Electron main process спавнит Python бэкенд как child process:

1. **Запуск**: `spawn(python3, [main.py])` с очисткой `ELECTRON_RUN_AS_NODE` из env
2. **Health polling**: цикл `fetch(/health)` каждые 200мс, до 50 попыток (10с)
3. **Auto-restart**: при крэше Python (exit code != 0) — перезапуск через 2с
4. **Graceful shutdown**: `SIGTERM` при закрытии Electron

### dev.sh — Однокомандный запуск

Скрипт `scripts/dev.sh`:
1. Запускает Python бэкенд в фоне
2. Ждёт `/health` ответ
3. Снимает `ELECTRON_RUN_AS_NODE` из окружения
4. Запускает Electron overlay
5. `trap cleanup EXIT` — убивает оба процесса при Ctrl+C

---

## Структура проекта

```
AxelAiAssistant/
├── backend/
│   ├── main.py              # Точка входа, FastAPI app + lifespan, все эндпоинты
│   ├── config.py            # Конфигурация, загрузка .env
│   ├── audio_capture.py     # Dual audio capture (mic + BlackHole)
│   ├── transcription.py     # Deepgram WebSocket клиент
│   ├── transcription_whisper.py # Локальная Whisper-транскрипция (pywhispercpp/GGML)
│   ├── question_detector.py # Детекция вопросов (heuristics + debounce)
│   ├── llm_client.py        # OpenAI GPT-4o streaming + format_document()
│   ├── file_parser.py       # Извлечение текста из DOC/DOCX
│   ├── screenshot.py        # Захват экрана (Pillow)
│   ├── context_manager.py   # История разговора
│   ├── routes.py            # SSE queue + emit_event утилита
│   ├── requirements.txt     # Python зависимости
│   ├── profile.md           # Профиль кандидата (кастомизация)
│   └── job_description.md   # Описание вакансии (кастомизация)
│
├── overlay/
│   ├── electron.vite.config.ts  # Конфиг electron-vite (externalizeDepsPlugin)
│   ├── package.json
│   ├── postcss.config.cjs
│   ├── tailwind.config.cjs
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   └── src/
│       ├── index.html           # HTML + Google Fonts (DM Sans, JetBrains Mono)
│       ├── main.tsx
│       ├── main/
│       │   ├── index.ts         # Electron main process (stealth, hotkeys, IPC)
│       │   └── child_process.ts # Python backend lifecycle
│       ├── preload/
│       │   └── index.ts         # IPC bridge (6 методов)
│       ├── components/
│       │   ├── TopBar.tsx       # Верхняя панель: drag, лого, кнопки, меню
│       │   ├── InputBar.tsx     # Ручной ввод вопросов
│       │   ├── AnswerView.tsx   # Отображение ответа (markdown + streaming)
│       │   ├── AnswerNav.tsx    # Навигация по истории ответов
│       │   └── SettingsPanel.tsx # Панель настроек (slide-in overlay)
│       ├── hooks/
│       │   ├── useSSE.ts        # EventSource + auto-reconnect + answer history
│       │   └── useHotkeys.ts    # IPC hotkey bridge (map action → handler)
│       ├── styles/
│       │   └── globals.css      # Дизайн-система: glassmorphism, toggles, slider
│       └── types/
│           └── electron.d.ts    # Типы window.electronAPI
│
├── scripts/
│   ├── setup.sh             # Установка зависимостей
│   └── dev.sh               # Запуск в dev-режиме
│
├── docs/
│   ├── ARCHITECTURE.md      # Этот файл
│   └── BUGFIX_NOTES.md      # Заметки по отладке
│
├── .env.example             # Шаблон API ключей
├── README.md                # Документация (EN)
└── README.ru.md             # Документация (RU)
```

---

## v2 (ноябрь 2026): суфлёр для защиты лаб и собеседований

Новый вход бэкенда — `backend/app.py` (старый `main.py` + React-оверлей оставлены для истории).

```
audiotee (Core Audio tap) ─┐                          ┌─ AnswerEngine: claude-code (подписка, 2 тёплых процесса)
                           ├─ DeepgramStream ×2 ─ TurnManager ─┤             anthropic API (Haiku/Sonnet 5.5, кэш 1 ч)
sounddevice (микрофон) ────┘   (nova-3, ru)     (конец реплики) └─ openai (запасной)
                                                                   │
                                     SSE /events ─ static/ui.html (окно Electron или браузер)
```

| Модуль | Роль |
|---|---|
| `audio_sources.py` | TapSource (audiotee), MicSource (с эхо-гейтом), BlackHoleSource, NullSource (тесты), `tap_selftest` |
| `deepgram_stream.py` | WebSocket Nova-3 ru: interim / final / UtteranceEnd, KeepAlive, переподключение |
| `turns.py` | Реплика преподавателя копится до речи студента; ответ по паузе 0,7–1,1 с или UtteranceEnd; фильтр «угу/так»; режим «только вопросы» (`is_request`); продолжение реплики → continuation (дополнение); эхо-фильтр |
| `answer_engine.py` | Промпты (учёба/собес), формат «Скажи + Если уточнят», цепочка провайдеров с фолбэком |
| `codex_engine.py` | Codex CLI через stdio JSON-RPC, временный диалог на работу, поток `item/agentMessage/delta`, отмена через `turn/interrupt` |
| `cc_engine.py` | Пул `claude -p --input-format stream-json` с системным промптом-файлом, обновление после 20 вопросов |
| `context_pack.py` | Папка предмета → работы (подпапки) + `_common.md`; режим собеседования — profile/job |
| `static/ui.html` | Интерфейс: индикаторы звука/распознавания/модели, ответ крупно, чат, история, настройки |

При наличии ключа OpenAI и отсутствии сохранённого выбора FlackonAI выбирает GPT-6 Luna Standard (API). Вариант `openai:gpt-6-luna:fast` отправляет `service_tier=fast` для текста и изображений. Standard отправляет `service_tier=default`. Фактический тариф из события `response.completed` попадает в журнал. В настройках `openai:gpt-6-luna` использует Responses API с `reasoning.effort=none` и `store=false`, а `gpt-6-luna` использует Codex CLI. Локальный файл `~/.axel-assistant/openai.key` (права 0600) имеет приоритет над `OPENAI_API_KEY`. После замены ключа перезапустите приложение. Для семейства GPT-4.1 текст и изображения передаются в потоковый Chat Completions через `api.openai.com`. Ошибки возвращаются в интерфейс. Переключение на подписку выполняется вручную через список моделей.

Для Codex нужен вход через `codex login`. В настройках доступны GPT-6.2 Sol, GPT-6.3 Astra и GPT-6 Luna с уровнем рассуждения low. При выборе Codex бэкенд передаёт материалы в первом запросе и сохраняет контекст до сброса или смены модели. Для пакета из двух работ оба диалога прогреваются параллельно. Зелёный индикатор показывает готовность выбранной работы. При ошибке Codex интерфейс выводит сообщение, сменить провайдера можно в настройках.

API: `/events` (SSE), `/state`, `/listen/{start,stop,toggle,restart}`, `/ask`, `/cancel`, `/screenshot`, `/lab`, `/mode`,
`/model`, `/keys`, `/selftest`, `/pack`, `/settings`, `/audio/test`, `/open-privacy`, `/reset`, `/debug/inject` (тест без Zoom).

**Приложение (24.11.2026):** `scripts/install_app.sh` → `npm run app` (electron-vite + electron-builder `--mac dir`) →
`/Applications/FlackonAI.app` + ярлык на рабочем столе. Подпись ad-hoc (`identity: "-"`), без hardened runtime;
в Info.plist `LSUIElement` (нет Dock) и `NSMicrophoneUsageDescription` / `NSAudioCaptureUsageDescription` — без них macOS
не даёт процессам приложения (python → audiotee) микрофон и системный звук. `child_process.ts` в собранном режиме берёт
живой бэкенд из папки проекта (`~/.axel-assistant/project_dir`, иначе путь сборки `__AXEL_PROJECT_DIR__`) и его `.venv`,
окружение — из `zsh -ilc env` (PATH к `claude`, прокси), лог — `~/.axel-assistant/backend.out`, имя приложения для
подсказок о разрешениях — в `AXEL_HOST_APP`. Сначала окно-заставка, потом `/ui`; второй запуск показывает окно (single instance).

Electron (`overlay/src/main/index.ts`) грузит `http://127.0.0.1:8765/ui`, ставит окно на не основной монитор,
глобальные хоткеи ⌘⇧A/S/M/D/X/1–9/\\, переключатели stealth/поверх окон через preload.
