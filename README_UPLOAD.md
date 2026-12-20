# kboklaunch-content

Самостоятельный репозиторий данных, которые лаунчер сможет загружать отдельно от выпуска приложения. Включает панорамы, соответствие версий, каналы, серверы, JSON-схемы, GitHub Actions и инструменты проверки.

Промт для создания новой панорамы сохранён в `PROMPT_NEW_PANORAMA.md`.

Проверка локально:

```powershell
python tools/validate.py
python tools/update_versions.py
python tools/build_index.py
```

Перед первым push проверь workflow в GitHub Actions и соответствие репозиторию. Данные предназначены для отдельного репозитория; это не Rust workspace.
