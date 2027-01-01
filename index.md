---
layout: home
list_title: Статьи
---

<div class="blog-intro">
  <img class="blog-icon" src="{{ page.image.path | relative_url }}" alt="" width="{{ page.image.width }}" height="{{ page.image.height }}">
  <div>
    <h1 class="blog-heading">{{ site.title | escape }}</h1>
    <p>{{ site.description | escape }}</p>
    <nav class="blog-badges" aria-label="Навигация блога">
      <span aria-current="page"><img src="{{ '/assets/badges/home.svg' | relative_url }}" width="106" height="30" alt="Главная"></span>
      <a href="{{ '/feed.xml' | relative_url }}"><img src="{{ '/assets/badges/rss.svg' | relative_url }}" width="127" height="30" alt="Подписаться по RSS"></a>
      <a href="{{ '/sitemap.xml' | relative_url }}"><img src="{{ '/assets/badges/sitemap.svg' | relative_url }}" width="144" height="30" alt="Sitemap — карта сайта в XML"></a>
      <span class="blog-count">
        <span>Записи</span>
        <span>{{ site.posts.size }}</span>
      </span>
    </nav>
  </div>
</div>
