# Регламент релизов (Enterprise baseline)

Дата: 20 марта 2026

## 1) Цель
- Выпускать предсказуемые и воспроизводимые релизы.
- Исключить утечки `.env`, случайные артефакты сборки и нерепродьюсируемые поставки.
- Подтверждать качество релиза через единый pipeline.

## 2) Обязательные pre-release проверки
- `bash scripts/security_preflight.sh .env`
- `bash scripts/one_command_green.sh`
- `BASE_URL=http://127.0.0.1:8012 EMAIL=... PASSWORD=... bash scripts/slo_gate.sh`

Минимальные критерии:
- unit tests: OK
- frontend build: OK
- smoke API/GEO/e2e: OK
- SLO gate: OK

## 3) One-button релиз
- Локально или на сервере:

```bash
RUN_SMOKE=true \
BASE_URL=http://127.0.0.1:8012 \
EMAIL=admin@... \
PASSWORD=... \
bash scripts/enterprise_one_button.sh
```

Скрипт выполняет:
1. security preflight  
2. full green gate  
3. SLO gate  
4. release pack (чистый архив + checksum + manifest)

## 4) Что запрещено в релиз-архиве
- любые `.env*` кроме `.env.example`
- `node_modules`
- `frontend/dist`
- `backend/app/frontend_dist`
- `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`

Проверка выполняется скриптами `make_clean_archive.sh` и `release_pack.sh`.

## 5) Артефакты релиза
- `seo-geo-box_release_<timestamp>.tar.gz`
- `seo-geo-box_release_<timestamp>.tar.gz.sha256`
- `seo-geo-box_release_<timestamp>.manifest.txt`

Manifest обязан содержать:
- дата/время релиза
- SHA256
- текущий git head
- версии node/npm/python
- отметка, что архив чистый

## 6) Пост-релиз чек
- `docker compose ps` — сервисы в `running/healthy`
- `/api/health` — `status=ok`
- smoke endpoints — 200
- GEO/reliability smoke — OK
- проверка логина UI и 2-3 ключевых сценариев вручную

## 7) Rollback
- использовать предыдущий подтверждённый release-архив
- восстановить `.env` из безопасного хранилища
- поднять стек `docker compose up -d --build`
- повторить `smoke_api_ci.sh` и `smoke_geo_reliability.sh`
