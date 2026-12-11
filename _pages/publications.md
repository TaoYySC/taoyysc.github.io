---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% for post in site.publications reversed %}
<p>{{ post.authors | escape | replace: 'Tao Yang', '<strong>Tao Yang</strong>' }}. {{ post.title | escape }}. <em>{{ post.venue | escape }}</em> (IF: {{ post.impact_factor | escape }}).</p>
{% endfor %}
