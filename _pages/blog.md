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
        <article class="post-card{% if post.url == '/blog/toolpro-code-mode/' %} post-card--toolpro{% endif %}">
          <div class="post-card-copy">
            <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %-d, %Y" }}</time>
            <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
            <p>{{ post.description | escape }}</p>
          </div>
          {% if post.url == '/blog/toolpro-code-mode/' %}
          <figure class="interface-visual">
            <figcaption>One program triages a repository</figcaption>
            <ol class="visual-workflow">
              <li><span>MCP tool</span><strong>List open pull requests</strong></li>
              <li><span>HTTP API</span><strong>Fetch CI status for each PR</strong></li>
              <li><span>Local function</span><strong>Group PRs with failing checks</strong></li>
            </ol>
            <p class="visual-result">Returns a report of failing PRs</p>
          </figure>
          {% endif %}
        </article>
      </li>
    {% endfor %}
  </ul>
</main>
