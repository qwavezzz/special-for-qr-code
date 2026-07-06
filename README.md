# Special for QR code — архивная страница Medical-Diss

Готовая статическая страница для GitHub Pages: копия/справочная версия страницы результатов поиска Medical-Diss по запросу **«озонотерапия»**, страница 3.

## Что внутри

- `index.html` — основная страница, готовая для GitHub Pages.
- `.nojekyll` — отключает обработку Jekyll на GitHub Pages.
- `robots.txt` — просит поисковые системы не индексировать копию.

## Как залить в пустой репозиторий

```bash
git clone https://github.com/qwavezzz/special-for-qr-code.git
cd special-for-qr-code
# Скопируйте сюда файлы из архива, затем:
git add .
git commit -m "Add static Medical-Diss archive page"
git push origin main
```

Если репозиторий совсем пустой и ветка `main` ещё не создана:

```bash
git init
git branch -M main
git remote add origin https://github.com/qwavezzz/special-for-qr-code.git
git add .
git commit -m "Add static Medical-Diss archive page"
git push -u origin main
```

## Как включить GitHub Pages

1. Откройте репозиторий на GitHub.
2. Перейдите в **Settings → Pages**.
3. В **Build and deployment** выберите **Deploy from a branch**.
4. Выберите ветку `main` и папку `/ (root)`.
5. После публикации страница будет доступна примерно по адресу:

```text
https://qwavezzz.github.io/special-for-qr-code/
```

## Юридическая пометка

Эта страница не является официальным зеркалом Medical-Diss. Она содержит заголовки, библиографические сведения, ссылки на оригиналы и краткие справочные описания. Тексты диссертаций не копировались полностью.

Исходная страница: https://medical-diss.com/poisk?q=%D0%BE%D0%B7%D0%BE%D0%BD%D0%BE%D1%82%D0%B5%D1%80%D0%B0%D0%BF%D0%B8%D1%8F&page=3
