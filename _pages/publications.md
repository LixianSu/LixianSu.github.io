---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  You can also find my articles on <u><a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

## Published articles

{% assign articles = site.publications | sort: "path" %}
{% for post in articles reversed %}
  {% include archive-single.html %}
{% endfor %}
