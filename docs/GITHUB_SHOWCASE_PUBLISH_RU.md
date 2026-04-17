# GitHub: безопасная публикация showcase

## 1) Рабочая папка
`/Users/macbook/Documents/New project/youpiter_showcase_prep/seo-geo-box_showcase_public`

## 2) Быстрая самопроверка
```bash
cd "/Users/macbook/Documents/New project/youpiter_showcase_prep/seo-geo-box_showcase_public"
rg -n --hidden --glob '!.git' '(SECRET_KEY|API_KEY|TOKEN|PASSWORD|DATABASE_URL|sk-aitunnel|188\.225\.39\.156)'
```
Ожидаемо: только безопасные шаблонные упоминания в документации.

## 3) Инициализация git и push
```bash
cd "/Users/macbook/Documents/New project/youpiter_showcase_prep/seo-geo-box_showcase_public"
git init
git add .
git commit -m "Initial public showcase"
git branch -M main
git remote add origin git@github.com:Gudvin82/seo-geo-smm-box-showcase.git
git push -u origin main
```

## 4) Рекомендуемый режим репозитория
- Visibility: `Public`
- Wiki: `Off`
- Issues: `On` (по желанию)
- Discussions: `Off` (по желанию)

## 5) Защита идеи
- Не публиковать полный backend и приватные сервисы.
- Любые advanced-модули (ядро ранжирования/измерений) держать только в private repo.
- На публичном репо оставить только mock-контракты и архитектуру.
