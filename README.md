# Finance AI Bot

Личный финансовый помощник в Telegram. Пишешь, говоришь или фотографируешь чек — ИИ сам разбирает операцию
и предлагает её записать. Вся картина денег — в Telegram Mini App.

> **Версия 0.9.0** — первая публичная. Код опубликован без истории разработки: секреты, личные данные
> и служебные скрипты удалены. Изменения — в [CHANGELOG.md](CHANGELOG.md).

## Для пользователей

### Что умеет

| Возможность | Как работает |
|---|---|
| Расходы и доходы | Текстом («такси 25 000»), голосом или фото чека. ИИ определяет сумму, категорию и дату и показывает карточку: записать или поправить |
| Долги | Кто кому должен и до какого числа |
| Кредиты | Сумма, ставка, ежемесячный платёж, сколько выплачено, дата следующего платежа |
| Бюджеты | Лимит на категорию, оповещения при 80% и 100% |
| Цели и вклады | Накопления и вклады в одном месте |
| Регулярные платежи | Сохранённые платежи и напоминания о них |
| Отчёты | Отчёты и выгрузка в Excel, ежедневная сводка картинкой, ежедневный «пульс» от ИИ |
| ИИ-чат | Вопросы о своих финансах в свободной форме |
| Курсы валют | Курсы ЦБ Узбекистана. Если ЦБ недоступен, бот показывает последние сохранённые и предупреждает об этом |
| Mini App | Дашборд, история, долги, кредиты, цели, вклады, бюджеты, лидерборд. Русский и узбекский |

### Как пользоваться

1. Откройте бота и нажмите `/start`.
2. Напишите операцию обычными словами («обед 45 000»), отправьте голосовое или фото чека.
3. Проверьте карточку и нажмите «Записать».
4. Всё остальное — в Mini App: кнопка меню рядом с полем ввода.

Команды: `/help` — подсказка, `/history` — последние операции, `/report` — отчёт, `/debts` — долги,
`/credits` и `/add_credit` — кредиты.

## Для разработчиков

### Стек

- **Бот:** Python 3.12, aiogram 3, APScheduler
- **API:** FastAPI, Uvicorn
- **База:** PostgreSQL 16, SQLAlchemy 2 (async) + asyncpg
- **ИИ:** Anthropic Claude Haiku 4.5 — разбор текста и фото чеков, аналитика, чат
- **Голос:** Yandex SpeechKit
- **Mini App:** React, TypeScript, Vite, Tailwind CSS, Recharts
- **Деплой:** Docker (двухэтапная сборка), Railway

### Архитектура

```mermaid
flowchart LR
  U[Пользователь Telegram] -->|текст, голос, фото| B[Бот aiogram]
  U -->|Mini App| M[React Mini App]
  M -->|initData с подписью Telegram| A[FastAPI]
  B --> C[core: ИИ-разбор, отчёты, курсы]
  A --> C
  C -->|Claude API| L[Anthropic]
  B -->|голос| S[Yandex SpeechKit]
  B --> D[(PostgreSQL)]
  A --> D
  T[Планировщик] -->|напоминания, отчёты| B
  ADM[Админ-панель] -->|JWT| A
```

Папки: `bot/` — обработчики, клавиатуры, планировщики; `api/` — FastAPI и роутеры Mini App и админки;
`core/` — ИИ, отчёты, Excel, шифрование; `db/` — модели и репозитории; `mini_app/` — фронтенд; `admin/` — админ-панель.

### Быстрый старт (локально)

Нужно: Python 3.12, Node.js 20, Docker, токен бота от [@BotFather](https://t.me/BotFather) и ключ Anthropic API.

```bash
git clone https://github.com/zmustafo/finance-ai-bot.git
cd finance-ai-bot
cp .env.example .env              # заполните переменные из таблицы ниже
docker compose up -d postgres     # PostgreSQL на localhost:5432
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd mini_app && npm ci && npm run build && cd ..
python main.py
```

Для локальной базы из `docker-compose.yml`:
`DATABASE_URL=postgresql+asyncpg://finance_user:change_me_local@localhost:5432/finance_bot`.
Этот пароль — только для разработки.

Без `WEBHOOK_URL` бот работает в режиме polling, API поднимается на `http://localhost:8000`, таблицы создаются при старте.
Telegram открывает Mini App только по публичному HTTPS-адресу: для проверки на телефоне нужен туннель или деплой,
адрес задаётся в `MINI_APP_URL`.

### Переменные окружения

| Переменная | Нужна | Назначение |
|---|---|---|
| `BOT_TOKEN` | да | Токен бота от @BotFather |
| `OWNER_TELEGRAM_ID` | да | Telegram ID владельца бота |
| `ANTHROPIC_API_KEY` | да | Ключ Anthropic API |
| `DATABASE_URL` | да | `postgresql+asyncpg://user:password@host:5432/db` |
| `DB_ENCRYPTION_KEY` | в продакшене | Ключ Fernet для шифрования сообщений в базе. Без него бот создаёт временный ключ, и после перезапуска старые сообщения не прочитать. Потеря ключа — потеря зашифрованных данных |
| `YANDEX_STT_API_KEY` | для голоса | Ключ Yandex SpeechKit |
| `WEBHOOK_URL`, `WEBHOOK_SECRET` | в продакшене | Публичный HTTPS-адрес и секрет вебхука |
| `MINI_APP_URL` | для Mini App | Адрес Mini App и разрешённый источник CORS |
| `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `ADMIN_JWT_SECRET`, `ADMIN_SLUG` | для админ-панели | Без пароля панель отключена, без `ADMIN_SLUG` её адрес отдаёт 404 |
| `ADMIN_ALLOWED_IPS` | нет | Белый список IP для админ-панели |
| `DEBUG` | нет | `true` только локально: без подписи Telegram API считает запрос запросом владельца |
| `APP_HOST`, `APP_PORT` | нет | Адрес API, по умолчанию `0.0.0.0:8000`; Railway задаёт `PORT` сам |

`OPENAI_API_KEY` и `GOOGLE_CREDENTIALS_JSON` есть в настройках, но код их не использует.

Генерация ключей:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"   # DB_ENCRYPTION_KEY
python -c "import secrets; print(secrets.token_urlsafe(32))"                                 # WEBHOOK_SECRET, ADMIN_JWT_SECRET, ADMIN_SLUG
```

### Деплой

Пошагово для Railway — [DEPLOY.md](DEPLOY.md). Docker-образ собирает Mini App и backend в один контейнер (`Dockerfile`).

### Безопасность

- Запросы Mini App проверяются по подписи Telegram `initData` (HMAC-SHA256), подпись живёт 24 часа.
- Сообщения бота и ИИ-чата хранятся в базе зашифрованными (Fernet).
- Админ-панель спрятана за секретным адресом, вход по JWT, доступ можно ограничить по IP.
- Ключи и пароли — только в переменных окружения, `.env` в `.gitignore`.
- `DEBUG=true` в продакшене недопустим.

Нашли уязвимость — сообщите по правилам из [SECURITY.md](SECURITY.md), не в открытых issues.

## История и планы

Версия 0.9.0 сделана до интенсива Mohirdev «AI-era junior». Дальше проект развивается по шести фазам интенсива:
брейншторм, исследование, план, сборка, запуск, разбор. Работа идёт в репозитории
[mohirdev-intensive/finance-ai-bot-mohirdev](https://github.com/mohirdev-intensive/finance-ai-bot-mohirdev),
там же PRD, решения и журнал работы с ИИ. Идеи развития — в [IDEAS.md](IDEAS.md).

## Лицензия

[GNU AGPL-3.0](LICENSE) © 2026 zmustafo.

Код можно бесплатно использовать, менять и запускать у себя. Если вы распространяете изменённую версию или запускаете её как сервис для других людей, откройте её исходный код под той же лицензией и сохраните указание автора.
