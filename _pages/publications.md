---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% for post in site.publications %}
<p>
  {{ post.authors | escape | replace: 'Tao Yang', '<strong>Tao Yang</strong>' }}.
  {{ post.title | escape }}. {{ post.status | escape }}.
  {% if post.year and post.posted_on == nil %}{{ post.year | escape }}.{% endif %}
  {% if post.status == 'Published' or post.status == 'Accepted' or post.status == 'Preprint' %}
    {% if post.venue %}<em>{{ post.venue | escape }}</em>.{% endif %}
  {% endif %}
  {% if post.posted_on %}{{ post.posted_on | escape }}.{% endif %}
  {% if post.doi_url %}<a href="{{ post.doi_url | escape }}">DOI</a>.{% endif %}
</p>
{% endfor %}
