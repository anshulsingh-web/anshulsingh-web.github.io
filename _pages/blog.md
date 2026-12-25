---
layout: default
permalink: /blog/
title: Blogs
nav: true
nav_order: 1
pagination:
  enabled: true
  collection: posts
  permalink: /page/:num/
  per_page: 5
  sort_field: date
  sort_reverse: true
  trail:
    before: 1
    after: 3
---
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-40C1ZZ3Q56"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-40C1ZZ3Q56');
</script>
<div class="post">

  <div class="header-bar">
    <h1>Blogs</h1>
    <h2>Thoughts, Theory & The Unseen</h2>
  </div>

  {% if site.display_tags %}
  <div class="tag-category-list">
    <ul class="p-0 m-0">
      {% for tag in site.display_tags %}
        <li>
          <i class="fa-solid fa-hashtag fa-sm"></i> 
          <a href="{{ tag | slugify | prepend: '/blog/tag/' | relative_url }}">{{ tag }}</a>
        </li>
        {% unless forloop.last %}&nbsp;&bull;&nbsp;{% endunless %}
      {% endfor %}
    </ul>
  </div>
  {% endif %}

  <ul class="post-list">
    {% for post in paginator.posts %}
    <li>
      <h3>
        <a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </h3>
      <p>{{ post.description }}</p>
      <p class="post-meta">
        {{ post.date | date: '%B %d, %Y' }} &nbsp; &middot; &nbsp;
        {% assign read_time = post.content | number_of_words | divided_by: 180 | plus: 1 %}
        {{ read_time }} min read
      </p>
    </li>
    {% endfor %}
  </ul>

  {% if paginator.total_pages > 1 %}
  <div class="pagination">
    <ul>
      {% if paginator.previous_page %}
        <li><a href="{{ paginator.previous_page_path | relative_url }}">&laquo; Prev</a></li>
      {% else %}
        <li><span class="disabled">&laquo; Prev</span></li>
      {% endif %}
      
      <li><span class="page_number">Page: {{ paginator.page }} of {{ paginator.total_pages }}</span></li>

      {% if paginator.next_page %}
        <li><a href="{{ paginator.next_page_path | relative_url }}">Next &raquo;</a></li>
      {% else %}
        <li><span class="disabled">Next &raquo;</span></li>
      {% endif %}
    </ul>
  </div>
  {% endif %}

  <hr>

  <div style="text-align: center; margin-top: 40px; color: #777;">
    <i class="fa-solid fa-comments fa-2x"></i>
    <br><br>
    <p>I am working on more articles and always open to suggestions, discussions on these topics. 😃</p>
  </div>

</div>

<style>
.post .header-bar { text-align: left; border-bottom: 0; padding: 0 0 1rem; }
.post .header-bar h1 { color: var(--global-text-color); font-size: 2rem; }
.post .header-bar h2 { font-size: 0.95rem; font-style: normal; color: var(--global-text-color-light); }
.post .post-list li { border: 1px solid var(--global-divider-color); border-left: 4px solid var(--global-theme-color); border-radius: 10px; padding: 1.1rem 1.25rem; margin-bottom: 1.25rem; background: var(--global-bg-color); transition: transform 0.2s; }
.post .post-list li:hover { transform: translateY(-3px); }
.post .post-list li h3 { margin-top: 0; font-size: 1.2rem; }
.post .post-list li p { font-size: 0.85rem; }
.post .post-list li p.post-meta { font-size: 0.75rem; }
.post .tag-category-list { font-size: 0.85rem; }
.post > div[style*="text-align: center"] { border: 1px dashed var(--global-theme-color); border-radius: 12px; padding: 1.5rem; background: var(--global-bg-color); }
.post > div[style*="text-align: center"] p { font-size: 0.85rem; }

/* Uniform sizes, matching the other pages */
.post .header-bar h1 { font-size: 2.5rem !important; }
.post .header-bar h2 { font-size: 1rem !important; font-weight: 400 !important; }
.post .post-list li h3 { font-size: 1.5rem !important; }
.post .post-list li p { font-size: 1rem !important; }
.post .post-list li p.post-meta { font-size: 0.9rem !important; }
.post .tag-category-list, .post .tag-category-list a { font-size: 1rem !important; }
.post > div[style*="text-align: center"] p { font-size: 1rem !important; }
</style>

{% include page_bg.liquid theme="blog" %}
{% include post_art.liquid %}
