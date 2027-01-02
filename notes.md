---
layout: page
title: notes
permalink: /notes/
---

Short notes (with images), grouped by month, newest first.
Each entry opens as its own page.

<!-- TOC -->
{% assign notes = site.notes | sort: "date" | reverse %}
{% assign months = notes | group_by_exp: "n", "n.date | date: '%b-%Y'" %}
{% for m in months %}
- [{{ m.name | upcase }}](#{{ m.name | downcase }})
{% for n in m.items %}
  - [{{ n.date | date: "%Y-%m-%d" }} — {{ n.title }}](#{{ n.slug }})
{% endfor %}
{% endfor %}
<!-- /TOC -->

{% for m in months %}
<h2 id="{{ m.name | downcase }}">{{ m.name | upcase }}</h2>

{% for n in m.items %}
<h3 id="{{ n.slug }}">{{ n.date | date: "%Y-%m-%d" }} — <a href="{{ n.url | relative_url }}">{{ n.title }}</a></h3>

{% if n.summary %}* {{ n.summary }}{% endif %}

{% endfor %}
{% endfor %}
