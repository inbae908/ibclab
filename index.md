---
---

# About

The IBC Lab, led by [Dr. In Bae Chung](members/in-bae-chung) in the M.E. Rinker, Sr. School of Construction Management at the University of Florida, studies how construction projects are managed and how their performance can be improved. We focus on collaborative risk management, performance benchmarking, and the use of data analytics, AI and blockchain to support project decisions. We also study the workforce and organizational practices that projects depend on.

# Updates

{% assign recent = site.data.news | slice: 0, 5 %}
{% assign older = site.data.news | slice: 5, 1000 %}

<details class="news" open>
<summary>Recent</summary>
<ul>
{% for item in recent %}
<li><span class="news-date">{{ item.date }}</span> <span>{{ item.text | markdownify | remove: "<p>" | remove: "</p>" | strip }}</span></li>
{% endfor %}
</ul>
</details>

{% if older.size > 0 %}
<details class="news">
<summary>Older</summary>
<ul>
{% for item in older %}
<li><span class="news-date">{{ item.date }}</span> <span>{{ item.text | markdownify | remove: "<p>" | remove: "</p>" | strip }}</span></li>
{% endfor %}
</ul>
</details>
{% endif %}

# Links

<ul class="links">
<li>{% include icon.html icon="fa-brands fa-google" %} <a href="https://scholar.google.com/citations?user=pUlbd3UAAAAJ">Google Scholar</a></li>
<li>{% include icon.html icon="fa-solid fa-user" %} <a href="https://dcp.ufl.edu/rinker/faculties/dr-in-bae-chung/">UF faculty page</a></li>
<li>{% include icon.html icon="fa-solid fa-building-columns" %} <a href="https://dcp.ufl.edu/rinker/">M.E. Rinker, Sr. School of Construction Management</a></li>
</ul>
