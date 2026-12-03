---
layout: page
permalink: /notes/
title: notes
description: Study notes with interactive viewers, grouped by topic. Written to come back to whenever I'm lost.
nav: true
nav_order: 4
---

<nav class="notes-toc mb-4">
  {% for section in site.data.notes %}
    <a class="notes-chip" href="#{{ section.id }}">{{ section.section }} · {{ section.notes | size }}</a>
  {% endfor %}
</nav>

{% for section in site.data.notes %}
  <section class="notes-section mb-5" id="{{ section.id }}">
    <h2 class="notes-section-title">{{ section.section }}</h2>
    {% if section.description %}
      <p class="text-muted">{{ section.description }}</p>
    {% endif %}
    {% for note in section.notes %}
      <a class="notes-card card mb-3" href="{{ note.url | relative_url }}">
        <div class="card-body">
          <h3 class="card-title notes-card-title">{{ note.title }} <i class="fa-solid fa-arrow-right fa-xs"></i></h3>
          <p class="card-text">{{ note.summary }}</p>
          {% if note.viewers %}
            <p class="card-text notes-meta"><i class="fa-solid fa-play fa-xs"></i> Interactive: {{ note.viewers }}</p>
          {% endif %}
          <p class="card-text notes-meta">
            {% for tag in note.tags %}<span class="notes-tag">{{ tag }}</span>{% endfor %}
            {% if note.updated %}<span class="notes-updated">Updated {{ note.updated | date: '%b %-d, %Y' }}</span>{% endif %}
          </p>
        </div>
      </a>
    {% endfor %}
  </section>
{% endfor %}

<style>
  .notes-chip { display: inline-block; border-radius: 999px; line-height: 1.4; text-decoration: none; font-size: 0.85rem; font-weight: 500; padding: 0.45em 0.9em; margin: 0 0.3rem 0.4rem 0; border: 1px solid var(--global-theme-color); color: var(--global-theme-color); background: transparent; }
  .notes-chip:hover { background: var(--global-theme-color); color: var(--global-bg-color); text-decoration: none; }
  .notes-section-title { font-size: 1.5rem; margin-bottom: 0.25rem; }
  .notes-card { display: block; color: inherit; border: 1px solid var(--global-divider-color); background: var(--global-card-bg-color); transition: border-color 0.15s ease; }
  .notes-card:hover { border-color: var(--global-theme-color); text-decoration: none; color: inherit; }
  .notes-card-title { font-size: 1.2rem; color: var(--global-theme-color); margin-bottom: 0.4rem; }
  .notes-meta { font-size: 0.85rem; color: var(--global-text-color-light); margin-bottom: 0.25rem; }
  .notes-tag { display: inline-block; padding: 0.1em 0.6em; margin: 0 0.35rem 0.25rem 0; border-radius: 999px; background: var(--global-divider-color); }
  .notes-updated { margin-left: 0.25rem; }
  @media (prefers-reduced-motion: reduce) { .notes-card { transition: none; } }
</style>
