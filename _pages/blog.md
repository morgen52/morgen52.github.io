---
layout: default
title: Blog
description: Research notes from Mugeng Liu on agent harnesses, tool interfaces, and execution runtimes.
permalink: /blog/
author_profile: true
---

# Blog

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) · {{ post.date | date: "%B %d, %Y" }}

  {{ post.description }}
{% endfor %}
