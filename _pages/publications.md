---
title: "Publications"
layout: page
permalink: /publications/
---

<header class="page-head" markdown="0">
  <p class="eyebrow">Research</p>
  <h1>Publications</h1>
</header>

<div id="pubList">
{% capture pre %}{% bibliography --query @unpublished %}{% endcapture %}
{% if pre contains "pub-entry" %}<h2>Preprints</h2>{{ pre }}{% endif %}

{% capture jour %}{% bibliography --query @article %}{% endcapture %}
{% if jour contains "pub-entry" %}<h2>Journal articles</h2>{{ jour }}{% endif %}

{% capture conf %}{% bibliography --query @inproceedings %}{% endcapture %}
{% if conf contains "pub-entry" %}<h2>Conference papers</h2>{{ conf }}{% endif %}
</div>
