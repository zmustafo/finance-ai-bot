# Changelog

Заметные изменения проекта, новые сверху. Формат — [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/), версии — [SemVer](https://semver.org/lang/ru/).

## 2026-12-16 — Первая публичная версия (0.9.0)

### Added
- Код бота, API, Mini App и админ-панели — без истории разработки.
- README, LICENSE (AGPL-3.0), SECURITY.md.
- `.dockerignore`: `.env`, `.git` и `node_modules` не попадают в Docker-образ.

### Changed
- Реальные ключи и адреса в документации заменены заглушками.
- Пароль локальной базы в `docker-compose.yml` и `alembic.ini` заменён на `change_me_local`.
- `DEPLOY.md`: переменные как в `config/settings.py` (`OWNER_TELEGRAM_ID`, `YANDEX_STT_API_KEY`, без `OPENAI_API_KEY`),
  формат `DATABASE_URL` для Railway, вебхук бот ставит сам.
- `.env.example`: секреты без значений — незаполненный пароль выключает админку, а не открывает её с известным паролем;
  добавлен `YANDEX_STT_API_KEY`, `DATABASE_URL` совпадает с `docker-compose.yml`.
- `.gitignore` закрывает `.env.*`, ключи `*.pem` и `*.key`, локальные настройки Claude Code.
- PostgreSQL из `docker-compose.yml` слушает только `127.0.0.1`.

### Removed
- Служебные скрипты владельца и материалы с личными данными.

### Security
- Админ-панель экранирует имена, @username, категории и тексты перед вставкой в страницу. Раньше имя из Telegram
  вида `<img onerror=…>` выполнялось в браузере админа и могло увести его вход (XSS).
