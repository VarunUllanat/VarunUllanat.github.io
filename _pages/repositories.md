---
layout: page
permalink: /repositories/
title: repositories
description: Code for my papers and other projects on GitHub.
nav: true
nav_order: 2
---

{% assign stats = site.data.repo_stats.repos %}

<div class="repo-grid">
{% for r in site.data.repositories.github_repos %}
  {% assign s = stats[r.repo] %}
  {% assign parts = r.repo | split: '/' %}
  <a class="repo-card{% if r.paper == 'ullanat2026breadth' or r.paper == 'ullanat2026learning' %} repo-card-phd{% endif %}" href="https://github.com/{{ r.repo }}">
    <div class="repo-head">
      <i class="fa-brands fa-github" style="font-size:1.4rem;margin-top:0.1rem"></i>
      <span class="repo-title"><span class="repo-owner">{{ parts[0] }}</span><span class="repo-name">{{ parts[1] }}</span></span>
      {% if r.role %}<span class="repo-role">{{ r.role }}</span>{% endif %}
    </div>
    <p class="repo-desc">{% if r.blurb %}{{ r.blurb }}{% elsif s and s.description != "" %}{{ s.description }}{% endif %}</p>
    <div class="repo-foot">
      {% if s %}
        {% if s.language != "" %}<span><span class="repo-lang-dot"></span>{{ s.language }}</span>{% endif %}
        <span><i class="fa-regular fa-star"></i> {{ s.stars }}</span>
        <span><i class="fa-solid fa-code-fork"></i> {{ s.forks }}</span>
      {% endif %}
      {% if r.paper_label %}<span class="repo-paper"><i class="fa-regular fa-file-lines"></i> {{ r.paper_label }}</span>{% endif %}
    </div>
  </a>
{% endfor %}
</div>

<p class="text-muted small mt-4">
  More on <a href="https://github.com/{{ site.data.repositories.github_user }}">github.com/{{ site.data.repositories.github_user }}</a>.
  {% if site.data.repo_stats.updated %}Stars as of {{ site.data.repo_stats.updated | date: '%b %Y' }}.{% endif %}
</p>
