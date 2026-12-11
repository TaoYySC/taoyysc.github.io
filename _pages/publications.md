---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% for post in site.publications %}
<p>{{ post.authors | escape | replace: 'Tao Yang', '<strong>Tao Yang</strong>' }}. {{ post.title | escape }}. {{ post.status | escape }}.{% if post.year %} {{ post.year | escape }}.{% endif %}{% if post.status == 'Published' or post.status == 'Accepted' %}{% if post.venue %} <em>{{ post.venue | escape }}</em>.{% endif %}{% endif %}</p>
{% endfor %}
