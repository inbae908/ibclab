---
title: People
nav:
  order: 2
  tooltip: Who we are
redirect_from: /team/
---

# People

{% include section.html %}

## Lab Director

{% capture portrait %}
{% include portrait.html lookup="in-bae-chung" %}
{% endcapture %}

{% include float.html content=portrait %}

Dr. In Bae Chung is an Assistant Professor in the M.E. Rinker, Sr. School of Construction Management. He came to the University of Florida in 2026 from the Construction Industry Institute at The University of Texas at Austin, where he was a Postdoctoral Fellow.

{% include button.html link="members/in-bae-chung" text="Read his biography" style="bare" %}

{% include section.html %}

## Lab Members

{% include list.html data="members" component="portrait" filter="role == 'phd' and group != 'alum'" %}
{% include list.html data="members" component="portrait" filter="role == 'masters' and group != 'alum'" %}
