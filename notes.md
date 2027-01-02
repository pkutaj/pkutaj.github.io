---
layout: page
title: notes
permalink: /notes/
---

reflections on computers + culture

{% assign notes = site.notes | sort: "date" | reverse %}
{% assign months = notes | group_by_exp: "n", "n.date | date: '%b-%Y'" %}
{% for m in months %}{% assign mi = forloop.index %}
- {{ mi }}. {{ m.name | upcase }}
{% for n in m.items %}
  - [{{ mi }}.{{ forloop.index }}. {{ n.title }}]({{ n.url | relative_url }})
{% endfor %}
{% endfor %}
