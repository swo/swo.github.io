---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

<ul>
{% for page in site.pages %}
  {% if page.title and page.url %}
  <li><a href="{{ base_path }}{{ page.url }}">{{ page.title }}</a></li>
  {% endif %}
{% endfor %}
</ul>
