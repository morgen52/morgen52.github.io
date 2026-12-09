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
        <article class="post-card">
          <div class="post-card-copy">
            <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
            <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
            <p>{{ post.description | escape }}</p>
          </div>
        </article>
      </li>
    {% endfor %}
  </ul>
</main>
