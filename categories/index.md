---
layout: page
title: "Coverage Desks"
description: "Browse Inside Dev dispatches across all six editorial coverage areas."
permalink: /categories/
---

{%- assign published_posts = site.posts | where_exp: "p", "p.status != 'draft'" -%}
<ul class="coverage-list">
  {%- for cat in site.data.categories -%}
    {%- assign cat_posts = published_posts | where: "category", cat.name -%}
    <li class="coverage-item">
      <a href="{{ cat.url | relative_url }}">
        <span class="coverage-name">{{ cat.name }} ({{ cat_posts.size }})</span>
        <span class="coverage-desc">{{ cat.description }}</span>
      </a>
    </li>
  {%- endfor -%}
</ul>
