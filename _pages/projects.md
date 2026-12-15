---
title: "Projects"
layout: page
permalink: /projects/
---

<header class="page-head" markdown="0">
  <p class="eyebrow">Work</p>
  <h1>Projects</h1>
  <p class="page-lede">Ongoing research projects.</p>
</header>

<div class="project-grid" markdown="0">
  {% for p in site.data.projects %}{% include project-card.html project=p %}{% endfor %}
</div>
