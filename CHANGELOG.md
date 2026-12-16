# Changelog

Заметные изменения проекта, новые сверху. Формат — [Keep a Changelog](https://keepachangelog.com/ru/1.1.0/), версии — [SemVer](https://semver.org/lang/ru/).

## 2026-12-16 — Первая публичная версия (0.9.0)

### Added
- Код бота, API, Mini App и админ-панели — без истории разработки.
- README, LICENSE (MIT), SECURITY.md.

### Changed
- Реальные ключи и адреса в документации заменены заглушками.
- Пароль локальной базы в `docker-compose.yml` и `alembic.ini` заменён на `change_me_local`.
- `DEPLOY.md`: переменные как в `config/settings.py` (`OWNER_TELEGRAM_ID`, `YANDEX_STT_API_KEY`, без `OPENAI_API_KEY`),
  формат `DATABASE_URL` для Railway, вебхук бот ставит сам.

### Removed
- Служебные скрипты владельца и материалы с личными данными.
