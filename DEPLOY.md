# 🚀 Деплой на Railway — пошаговая инструкция

## Шаг 1: Сборка Mini App

```bash
cd mini_app
npm run build
```

Папка `mini_app/dist/` будет отдаваться как статика через FastAPI.

## Шаг 2: Переменные окружения в Railway

Зайди в Railway → твой проект → Variables → добавь все:

```
BOT_TOKEN=токен_от_BotFather
DATABASE_URL=postgresql+asyncpg://user:password@host:5432/dbname
ANTHROPIC_API_KEY=sk-ant-api03-...
OPENAI_API_KEY=sk-...               # для Whisper (голос)
WEBHOOK_URL=https://ТВО-ПРИЛОЖЕНИЕ.railway.app
WEBHOOK_SECRET=сгенерируй_случайную_строку
DEBUG=false
MINI_APP_URL=https://ТВО-ПРИЛОЖЕНИЕ.railway.app
DB_ENCRYPTION_KEY=сгенерируй_ключ
ADMIN_PASSWORD=твой_пароль
ADMIN_JWT_SECRET=случайная_строка
ADMIN_SLUG=случайный_slug
```

### Генерация ключей (запусти локально):
```bash
# DB_ENCRYPTION_KEY:
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"

# WEBHOOK_SECRET и ADMIN_JWT_SECRET:
python -c "import secrets; print(secrets.token_urlsafe(32))"

# ADMIN_SLUG:
python -c "import secrets; print(secrets.token_urlsafe(12))"
```

## Шаг 3: Настройка статики Mini App

В `api/main.py` уже есть mount для статики.
После `npm run build` Railway сам подхватит `mini_app/dist/`.

## Шаг 4: Webhook вместо Polling

При WEBHOOK_URL != "" бот автоматически переключается в webhook режим.
URL для webhook: `https://ТВО-ПРИЛОЖЕНИЕ.railway.app/webhook`

## Шаг 5: Деплой

```bash
# В корне проекта:
git add .
git commit -m "production ready: voice input, currency, leaderboard"
git push railway main
```

Или через Railway CLI:
```bash
railway up
```

## ✅ Чеклист перед деплоем

- [ ] OPENAI_API_KEY добавлен (для голоса)
- [ ] WEBHOOK_URL задан
- [ ] DEBUG=false
- [ ] DB_ENCRYPTION_KEY задан
- [ ] ADMIN_PASSWORD задан
- [ ] Mini App собран: `npm run build`
- [ ] MINI_APP_URL указывает на Railway URL
