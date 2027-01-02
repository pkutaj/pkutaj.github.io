---
layout: page
title: notes
permalink: /notes/
---

Short notes (with images), newest first.
Each entry opens as its own page.

<!-- TOC -->
{% assign notes = site.notes | sort: "date" | reverse %}
{% for n in notes %}
- [{{ n.date | date: "%Y-%m-%d" }} — {{ n.title }}](#{{ n.date | date: "%Y-%m-%d" }})
{% endfor %}
<!-- /TOC -->

{% for n in notes %}
## {{ n.date | date: "%Y-%m-%d" }}
### [{{ n.title }}]({{ n.url | relative_url }})
{% if n.summary %}* {{ n.summary }}{% endif %}

{% endfor %}
