---
title: "About"
layout: default
permalink: /
---

<section class="hero fade-in-section" markdown="0">
  <div class="hero-text">
    <h1 class="hero-name">{{ site.name }}</h1>
    {% if site.tagline and site.tagline != "" %}<p class="hero-tagline">{{ site.tagline }}</p>{% endif %}
    <div class="pill-row">
      {% if site.links.cv and site.links.cv != "" %}<a class="pill pill--solid" href="{{ site.links.cv | prepend: '/' | relative_url }}" target="_blank" rel="noopener">{% include icon.html name="cv" %} CV</a>{% endif %}
      {% if site.email %}<a class="pill" href="mailto:{{ site.email }}">{% include icon.html name="envelope" %} {{ site.email }}</a>{% endif %}
      {% if site.links.google_scholar and site.links.google_scholar != "" %}<a class="pill" href="{{ site.links.google_scholar }}">{% include icon.html name="google-scholar" %} Scholar</a>{% endif %}
      {% if site.links.github and site.links.github != "" %}<a class="pill" href="{{ site.links.github }}">{% include icon.html name="github" %} GitHub</a>{% endif %}
      {% if site.links.orcid and site.links.orcid != "" %}<a class="pill" href="{{ site.links.orcid }}">{% include icon.html name="orcid" %} ORCID</a>{% endif %}
      {% if site.links.linkedin and site.links.linkedin != "" %}<a class="pill" href="{{ site.links.linkedin }}">{% include icon.html name="linkedin" %} LinkedIn</a>{% endif %}
    </div>
  </div>
  <img class="hero-photo" src="{{ site.photo | prepend: '/images/' | relative_url }}" alt="{{ site.name }}" width="280" height="280" fetchpriority="high">
</section>

<section class="block fade-in-section">

## About

<!-- Edit freely. -->
I am very fortunate and grateful to be advised by [Prof. Jing Huang](https://dbei.med.upenn.edu/staff/jing-huang-phd/) at the University of Pennsylvania, and at the Children's Hospital of Philadelphia by Profs. [Jing Huang](https://dbei.med.upenn.edu/staff/jing-huang-phd/) and [Rui Feng](https://dbei.med.upenn.edu/staff/rui-feng-phd/). I am also honored to work with [Prof. Zongwei Zhou](https://www.cs.jhu.edu/faculty/zongwei-zhou/) at Johns Hopkins University.

My research follows two connected threads: discovering measurable signals in clinical data, and testing whether those signals, and the AI that produces them, can be trusted. In **discovery**, I build agentic AI that turns what clinicians judge by eye into measurable, interpretable biomarkers. At Johns Hopkins, I develop agentic methods that [read CT the way a radiologist does](#pub-zhang2026readingct) and quantify CT findings, turning what radiologists describe qualitatively into interpretable, quantitative measurements. At CHOP, I use LLM agents to organize thousands of messy EHR variables into a medical taxonomy, to find [what separates true autism from overdiagnosis](#project-asd-overdiagnosis) among young children who screen positive on the M-CHAT.

In **trustworthy health AI**, I study when the conclusions of statistical models and medical AI can be relied on, through causal reasoning and careful evaluation. On the causal side, I developed a [framework for estimating spillover and temporal effects](#pub-zhang2026spillover) of treatments that change over time and reach connected neighbors. It separates direct, spillover, and total effects with theoretical guarantees, and I applied it to COVID-19 policies across 3,108 U.S. counties. I bring the same reasoning to [our autism project](#project-asd-overdiagnosis): to study which early-life exposures in the EHR relate to a true autism diagnosis, I give each variable a causal role before modeling. The model adjusts for confounders, such as demographics and birth characteristics, and for differences in healthcare access that change who gets diagnosed. It does not adjust for illness-driven care, such as sick visits and acute lab tests, because these can be mediators or colliders, and adjusting for them would bias the result. On the evaluation side, I led a [physician-evaluated study of where GPT-5 fails](#pub-zhang2026complexity) in real-world multimodal diagnosis.

</section>

{% if site.data.interests %}
<section class="block fade-in-section" markdown="0">
<h2>Research interests</h2>
<dl class="interest-groups">
  {% for g in site.data.interests %}
  <div>
    <dt>{{ g.group }}</dt>
    <dd class="pill-row">{% for i in g.items %}<span class="tag">{{ i }}</span>{% endfor %}</dd>
  </div>
  {% endfor %}
</dl>
</section>
{% endif %}

{% if site.data.experience %}
<section class="block fade-in-section" markdown="0">
<h2>Research experience</h2>
<ol class="timeline">
  {% for e in site.data.experience %}
  <li>
    <span class="timeline-years">{{ e.years }}</span>
    <div>
      <p class="timeline-title">{{ e.role }}</p>
      <p class="timeline-school">{{ e.org }}{% if e.lab %} · {{ e.lab }}{% endif %}</p>
      {% if e.pi %}<p class="timeline-detail">{% if e.pi contains ' and ' %}PIs{% else %}PI{% endif %}: {% if e.pi_url %}<a href="{{ e.pi_url }}">{{ e.pi }}</a>{% else %}{{ e.pi | markdownify | remove: '<p>' | remove: '</p>' | strip }}{% endif %}</p>{% endif %}
      {% if e.detail %}<p class="timeline-detail">{{ e.detail }}</p>{% endif %}
    </div>
  </li>
  {% endfor %}
</ol>
</section>
{% endif %}

{% if site.data.education %}
<section class="block fade-in-section" markdown="0">
<h2>Education</h2>
<ol class="timeline">
  {% for e in site.data.education %}
  <li>
    <span class="timeline-years">{{ e.years }}</span>
    <div>
      {% for d in e.degree %}<p class="timeline-title">{{ d }}</p>{% endfor %}
      <p class="timeline-school">{{ e.school }}{% if e.location %} · {{ e.location }}{% endif %}</p>
      {% if e.detail %}<p class="timeline-detail">{{ e.detail }}</p>{% endif %}
    </div>
  </li>
  {% endfor %}
</ol>
</section>
{% endif %}

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
<section class="block fade-in-section" markdown="0">
<h2>Selected publications</h2>
<div class="selected-pubs">
{{ selected }}
</div>
<a class="more-link" href="{{ '/publications/' | relative_url }}">All publications →</a>
</section>
{% endif %}

{% assign featured = site.data.projects | where: "featured", true %}
{% if featured.size > 0 %}
<section class="block fade-in-section" markdown="0">
<h2>Projects</h2>
<div class="project-grid">
  {% for p in featured limit: 4 %}{% include project-card.html project=p %}{% endfor %}
</div>
<a class="more-link" href="{{ '/projects/' | relative_url }}">All projects →</a>
</section>
{% endif %}

<section class="block fade-in-section" markdown="0">
<h2>Hobbies</h2>
<div class="pill-row">
  <span class="tag">Planting</span>
  <span class="tag">Hiking</span>
  <span class="tag">Cycling</span>
  <span class="tag">Tennis</span>
  <span class="tag">Collecting postcards</span>
</div>
</section>
