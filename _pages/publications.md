---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% include base_path %}

{% for pub in site.data.publications %}
  {{ pub.citation }}
  {% if pub.doi %}doi: <a href="http://doi.org/{{ pub.doi }}">{{ pub.doi }}</a>{% endif %} {% if pub.pdf %}pdf: <a href="{{ pub.pdf }}">pdf</a>{% endif %} {% if pub.url %} <a href="{{ pub.url }}">link</a>{% endif %}
{% endfor %}
