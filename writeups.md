---
layout: page
title: Writeups
permalink: /writeups/
---
{% if site.posts.size == 0 %}None yet.{% endif %}
{% for post in site.posts %}
- {{ post.date | date: "%Y-%m-%d" }} [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
