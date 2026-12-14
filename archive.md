---
layout: page
title: Archive
permalink: /archive/
---

<p class="archive-description">
  All published articles, organised chronologically.
</p>

{% assign current_year = "" %}

{% for post in site.posts %}
  {% assign post_year = post.date | date: "%Y" %}

  {% if post_year != current_year %}
    {% assign current_year = post_year %}
    <h2 class="archive-year">{{ current_year }}</h2>
  {% endif %}

  <article class="archive-entry">
    <div class="archive-entry-meta">
      <time datetime="{{ post.date | date_to_xmlschema }}">
        {{ post.date | date: "%b %d" }}
      </time>
    </div>

    <h3>
      <a href="{{ post.url | relative_url }}">
        {{ post.title | escape }}
      </a>
    </h3>

    {% if post.excerpt %}
      <p>{{ post.excerpt | strip_html | truncate: 180 }}</p>
    {% endif %}
  </article>
{% else %}
  <p class="empty-posts">No posts published yet.</p>
{% endfor %}
