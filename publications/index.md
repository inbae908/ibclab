---
title: Publications
nav:
  order: 3
  tooltip: Journal and conference papers
---

# Publications

{% include button.html type="google-scholar" link="pUlbd3UAAAAJ" text="Google Scholar profile" style="bare" %}

{% assign papers = site.data.citations | sort: "date" | reverse %}

<ul class="pub-list">
{% for p in papers %}
<li>
<a class="pub-title" href="{{ p.link }}">{{ p.title }}</a><br>
{{ p.authors | join: ", " | replace: "In Bae Chung", "<strong>In Bae Chung</strong>" }}<br>
<em>{{ p.publisher }}</em>, {{ p.date | date: "%Y" }}
{%- for b in p.buttons %} · <a href="{{ b.link }}">{{ b.text }}</a>{% endfor %}
</li>
{% endfor %}
</ul>
