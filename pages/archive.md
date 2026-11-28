---
layout: page
title: "Newsletter Archive"
description: "Chronological index of all Inside Dev issues, briefings, and technical analyses."
permalink: /archive/
---

{%- assign published_posts = site.posts | where_exp: "p", "p.status != 'draft'" -%}
<div class="feed-list">
  {%- for post in published_posts %}
    {% include article-card.html post=post variant="compact" %}
  {%- endfor %}
</div>
