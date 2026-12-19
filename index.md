---
layout: home
title: 지식 저장소
---

{% assign notes = site.pages | where_exp: "p", "p.path contains 'notes/'" | sort: "date" | reverse %}
{% for n in notes %}
- [{{ n.title }}]({{ n.url | relative_url }}){% if n.tags %} — {{ n.tags | join: ", " }}{% endif %}
{% endfor %}
