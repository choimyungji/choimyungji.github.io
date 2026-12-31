---
layout: page
title: 개인정보처리방침
permalink: /privacy-policy/
comment: false
---

앱을 선택하면 개인정보처리방침을 볼 수 있습니다.

{% assign policies = site.pages | where_exp: "p", "p.app" | sort: "app" %}
{% for p in policies %}* [{{ p.app }}]({{ p.url }})
{% endfor %}
