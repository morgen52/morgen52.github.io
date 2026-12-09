---
layout: research-blog
title: Blog
description: Research notes from Mugeng Liu on agent harnesses, tool interfaces, and execution runtimes.
permalink: /blog/
---
<main class="frame blog-index">
  <header class="blog-intro">
    <h1>Research Blog</h1>
    <p>Agent harnesses, tool interfaces, and execution runtimes.</p>
  </header>
  <ul class="post-list">
    {% for post in site.posts %}
      <li>
        <a class="post-card{% if post.url == '/blog/toolpro-code-mode/' %} post-card--toolpro{% endif %}" href="{{ post.url | relative_url }}">
          <div class="post-card-copy">
            <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
            <h2>{{ post.title | escape }}</h2>
            <p>{{ post.description | escape }}</p>
            <span class="post-read">Read article <span aria-hidden="true">→</span></span>
          </div>
          {% if post.url == '/blog/toolpro-code-mode/' %}
          <div class="interface-visual" aria-hidden="true">
            <div class="visual-program"><span>Agent</span><strong>Tool program</strong><small>Search · filter · rank</small></div>
            <div class="visual-arrow">↓</div>
            <div class="visual-service"><span>Service runtime</span><strong>Check · execute · replay</strong></div>
          </div>
          {% endif %}
        </a>
      </li>
    {% endfor %}
  </ul>
</main>
