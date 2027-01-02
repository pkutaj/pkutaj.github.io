---
layout: page
title: notes
permalink: /notes/
---

reflections on computers + culture

{% assign notes = site.notes | sort: "date" | reverse %}
{% assign months = notes | group_by_exp: "n", "n.date | date: '%b-%Y'" %}
<!-- TOC -->
{% for m in months %}{% assign mi = forloop.index %}
- [{{ mi }}. {{ m.name | upcase }}](#{{ m.name | downcase }})
{% for n in m.items %}
  - [{{ mi }}.{{ forloop.index }}. {{ n.title }}](#{{ n.slug }})
{% endfor %}
{% endfor %}
<!-- /TOC -->

{% for m in months %}{% assign mi = forloop.index %}
<h2 id="{{ m.name | downcase }}" style="font-size:1.15em;margin:1.5em 0 .4em">{{ mi }}. {{ m.name | upcase }}</h2>

{% for n in m.items %}
<h3 id="{{ n.slug }}" style="font-size:1em;font-weight:normal;margin:0 0 .4em">{{ mi }}.{{ forloop.index }}. <a href="{{ n.url | relative_url }}">{{ n.title }}</a></h3>

{% endfor %}
{% endfor %}
