---
layout: home
list_title: Статьи
---

<div class="blog-intro">
  <img class="blog-icon" src="{{ page.image.path | relative_url }}" alt="" width="{{ page.image.width }}" height="{{ page.image.height }}">
  <div>
    <h1 class="blog-heading">{{ site.title | escape }}</h1>
    <p>{{ site.description | escape }}</p>
    <nav class="blog-badges" aria-label="Ссылки блога">
      <a href="{{ '/' | relative_url }}"><img src="{{ '/assets/badges/blog.svg' | relative_url }}" width="154" height="30" alt="Открыть блог"></a>
      <a href="{{ '/feed.xml' | relative_url }}"><img src="{{ '/assets/badges/rss.svg' | relative_url }}" width="127" height="30" alt="Подписаться по RSS"></a>
      <a href="https://github.com/lexxz0ne/blog/actions/workflows/pages/pages-build-deployment"><img src="https://img.shields.io/github/deployments/lexxz0ne/blog/github-pages?label=GitHub%20Pages&amp;labelColor=242735&amp;style=for-the-badge" height="30" alt="Статус публикации GitHub Pages"></a>
    </nav>
  </div>
</div>
