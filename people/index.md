---
title: People
nav:
  order: 2
  tooltip: Who we are
redirect_from: /team/
---

# People

{% include section.html %}

{% capture portrait %}
{% include portrait.html lookup="in-bae-chung" %}
{% endcapture %}

{% include float.html content=portrait %}

## Principal investigator

Dr. In Bae Chung is an Assistant Professor in the M.E. Rinker, Sr. School of Construction Management. He came to the University of Florida in 2026 from the Construction Industry Institute at The University of Texas at Austin, where he was a Postdoctoral Fellow.

{% include button.html link="members/in-bae-chung" text="Read his biography" style="bare" %}

{% comment %}
  When students join, add a file for each in _members/ and uncomment this block.

{% include section.html %}
## Students and researchers
{% include list.html data="members" component="portrait" filter="role != 'principal-investigator' and group != 'alum'" %}
{% endcomment %}

{% include section.html %}

## Join us

We are recruiting Ph.D. students. If our research interests you, send us an email.

{% include button.html link="contact" text="Contact us" %}
