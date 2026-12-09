---
layout: research-blog
title: Blog
description: Research notes from Mugeng Liu on agent harnesses, tool interfaces, and execution runtimes.
permalink: /blog/
---
<main class="frame">
  <header class="blog-intro">
    <h1>Blog</h1>
    <p>Research notes on agent harnesses, tool interfaces, and execution runtimes.</p>
  </header>
  <ul class="post-list">
    {% for post in site.posts %}
      <li>
        <a class="post-card" href="{{ post.url | relative_url }}">
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>
          <h2>{{ post.title | escape }}</h2>
          <p>{{ post.description | escape }}</p>
          <span class="card-arrow" aria-hidden="true">↗</span>
        </a>
      </li>
    {% endfor %}
  </ul>
</main>
