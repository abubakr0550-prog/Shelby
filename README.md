# SHELBY Lab — сайт автокомплекса

Статический сайт (рестайл shelbylab.ru). Две самодостаточные страницы:

- `index.html` — главная
- `service.html` — страница услуги (выбор услуги через якорь, напр. `service.html#avtomojka`)

Видео, шрифты и логика встроены в файлы. Фотографии подгружаются по абсолютным ссылкам с shelbylab.ru.

## Публикация на GitHub Pages

### Вариант 1 — через сайт GitHub (без терминала)
1. Создайте новый репозиторий: **github.com → New repository** (например, `shelby-lab`), публичный.
2. На странице репозитория нажмите **Add file → Upload files**.
3. Перетащите файлы из этой папки: `index.html`, `service.html`, `.nojekyll`, `README.md`. Нажмите **Commit changes**.
4. Откройте **Settings → Pages**.
5. В разделе **Build and deployment** → **Source** выберите **Deploy from a branch**.
6. Branch: **main**, папка: **/ (root)**. Нажмите **Save**.
7. Через 1–2 минуты сайт будет доступен по адресу:
   `https://<ваш-логин>.github.io/<имя-репозитория>/`

### Вариант 2 — через терминал (git)
```bash
git init
git add index.html service.html .nojekyll README.md
git commit -m "SHELBY Lab site"
git branch -M main
git remote add origin https://github.com/<ваш-логин>/<репозиторий>.git
git push -u origin main
```
Затем включите Pages в **Settings → Pages** (Branch: main, /root).

## Свой домен
В **Settings → Pages → Custom domain** укажите домен и пропишите DNS-записи у регистратора (CNAME на `<логин>.github.io`).
