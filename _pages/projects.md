---
layout: page
title: Projects
permalink: /projects/
description: Selected research projects.
nav: true
nav_order: 2
---

Interactive demos are on my [research portfolio](https://ling27.github.io/human-centric-vision-demos/).

{% assign sorted_projects = site.projects | sort: "importance" %}
{% for p in sorted_projects %}

<section class="project" id="{{ p.slug }}">
  <a class="project-img" href="{{ p.link }}"><img src="{{ p.img | relative_url }}" alt="{{ p.alt }}" loading="lazy" width="1200" height="560"></a>
  <div class="project-text">
    <h2>{{ p.title }}</h2>
    <p class="project-meta">{{ p.dates }} | {{ p.meta }}</p>
    {{ p.content }}
    <p><a class="pl-btn" href="{{ p.link }}">{{ p.link_text }}</a>{% if p.paper %} <a class="pl-btn" href="{{ p.paper }}">Paper</a>{% endif %}</p>
  </div>
</section>
{% endfor %}
