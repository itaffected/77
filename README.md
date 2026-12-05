# 77 — one-page site

Одна HTML-страница, без сборки, JavaScript и зависимостей.

## Что менять

В `index.html`:
- имя и handle — в `<h1>` и `.sub`;
- текст о себе и Grok — два абзаца;
- контакты — внизу.

## Счётчик contributions

Число в шапке берётся из `stats.json`. GitHub Actions раз в день обновляет его из публичного профиля (`.github/workflows/update-contributions.yml`). Если JavaScript выключен, показывается последнее сохранённое значение.

## Посмотреть локально

```sh
cd grok-page
python3 -m http.server 8000
# открыть http://localhost:8000
```

## Выложить на GitHub Pages

1. Создать публичный репозиторий, например `77`.
2. Положить `index.html` в корень репозитория и запушить в `main`.
3. Settings → Pages → Build and deployment → Source: **Deploy from a branch** → `main` / `(root)`.
4. Через минуту страница будет здесь: `https://itaffected.github.io/77/`.

Если назвать репозиторий `itaffected.github.io`, страница откроется на `https://itaffected.github.io/`.

Никаких аналитик, куки и внешних шрифтов — только HTML и CSS.
