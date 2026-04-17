# Политика артефактов релиза

Дата: 20.03.2026

## 1) Source Archive (для аудита/разработки)
- Содержит только исходный код и документацию.
- Не должен содержать:
  - `.env`, приватные секреты
  - `node_modules`, `dist`, `backend/app/frontend_dist`
  - `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.ruff_cache`
  - macOS служебные файлы: `._*`, `.DS_Store`
  - тяжёлые QA-скриншоты (`docs/qa/screenshots`)

Команда:
```bash
bash scripts/make_clean_archive.sh
```

## 2) Release Pack (для поставки)
- Включает preflight безопасности, сборку, чистый архив, sha256, manifest.
- Цель: воспроизводимый пакет для релиза.

Команда:
```bash
bash scripts/release_pack.sh
```

Опции:
```bash
ENV_FILE=.env SKIP_BUILD=true OUT_DIR=/tmp bash scripts/release_pack.sh
```

## 3) QA Evidence Pack (отдельно)
- Скриншоты и тяжёлые артефакты QA хранятся отдельно от source/release архивов.
- Нужны для UX/визуального аудита, но не должны раздувать кодовый архив.

Рекомендация:
- передавать отдельным файлом/папкой при необходимости ревью UI.

## 4) Контроль качества упаковки
- Встроенные проверки в:
  - `scripts/make_clean_archive.sh`
  - `scripts/release_pack.sh`
- Если в архиве найден запрещённый контент — сборка падает.
