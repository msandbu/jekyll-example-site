---
layout: page
title: Posts
permalink: /posts/
---

{% for post in site.posts %}
<article class="post-card">
  <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
  <p class="post-meta">
    <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
  </p>
  <div class="post-summary">{{ post.excerpt }}</div>
</article>
{% endfor %}
