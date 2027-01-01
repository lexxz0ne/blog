<p align="center">
  <img src="assets/images/notebook.png" width="96" height="96" alt="Открытый блокнот с фиолетовой закладкой">
</p>

<h1 align="center">Заметки бэкенд-разработчика</h1>

<p align="center">О рынке труда, профессии и ИИ.</p>

<p align="center">
  <a href="https://lexxz0ne.github.io/blog/"><img src="assets/badges/blog.svg" alt="Открыть блог"></a>
  <a href="https://lexxz0ne.github.io/blog/feed.xml"><img src="assets/badges/rss.svg" alt="Подписаться по RSS"></a>
  <a href="https://github.com/lexxz0ne/blog/actions/workflows/pages/pages-build-deployment"><img src="https://img.shields.io/github/deployments/lexxz0ne/blog/github-pages?label=GitHub%20Pages&amp;labelColor=242735&amp;style=for-the-badge" height="30" alt="Статус публикации GitHub Pages"></a>
</p>

Статьи хранятся в Markdown. Создай файл `_posts/YYYY-MM-DD-slug.md` и укажи метаданные статьи в начале файла.

```markdown
---
title: Заголовок статьи
description: Краткое описание для результатов поиска.
---
```

## Локальный запуск

С установленными Ruby 3.1+ и Bundler выполни `bundle install`, затем `bundle exec jekyll serve`. Блог откроется на `http://localhost:4000/blog/`.

Для публикации в GitHub Pages выбери **Settings → Pages → Deploy from a branch**, ветку `main` и папку `/(root)`.

Публичный адрес для канонических ссылок и карты сайта задан в `_config.yml`. Правила `robots.txt` действуют из корня домена.
