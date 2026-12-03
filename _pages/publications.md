---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% assign articles = site.publications | sort: 'path' | reverse %}
<div class="publication-list">
  {% for paper in articles %}
    {% include publication-card.html paper=paper show_citation=true %}
  {% endfor %}
</div>
