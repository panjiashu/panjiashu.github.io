---
layout: home-subpage
permalink: /blog/
title: Blog
title_zh: 博客
description: Technical notes and essays on generative models and representation learning.
nav: true
nav_order: 4
---

<div class="blog-list">
  {% for post in site.data.blog %}
    {% assign date = post.month | append: '-01' %}
    <article class="blog-card">
      <p class="blog-meta-line">
        <span data-lang="en">{{ date | date: '%B %Y' }} · Generative Models</span>
        <span data-lang="zh" hidden>{{ date | date: '%Y 年 %-m 月' }} · 生成模型</span>
      </p>
      <h3>
        <a href="{{ post.url | relative_url }}">
          <span data-lang="en">{{ post.title | escape }}</span>
          <span data-lang="zh" hidden>{{ post.title_zh | escape }}</span>
        </a>
      </h3>
      <p data-lang="en">{{ post.summary | escape }}</p>
      <p data-lang="zh" hidden>{{ post.summary_zh | escape }}</p>
      <a class="blog-read-more" href="{{ post.url | relative_url }}">
        <span data-lang="en">Read post →</span>
        <span data-lang="zh" hidden>阅读全文 →</span>
      </a>
    </article>
  {% endfor %}
</div>
