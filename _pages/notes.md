---
layout: page
permalink: /notes/
title: blog
description: Study notes with interactive viewers, grouped by topic.
nav: true
nav_order: 4
---

{% assign note_count = 0 %}
{% assign viewer_count = 0 %}
{% assign last_updated = nil %}
{% for section in site.data.notes %}
{% for note in section.notes %}
    {% assign note_count = note_count | plus: 1 %}
    {% if note.viewers %}
      {% assign v = note.viewers | split: ' · ' %}
      {% assign viewer_count = viewer_count | plus: v.size %}
    {% endif %}
    {% if note.updated %}
      {% assign u = note.updated | date: '%Y-%m-%d' %}
      {% if last_updated == nil or u > last_updated %}{% assign last_updated = u %}{% endif %}
    {% endif %}
{% endfor %}
{% endfor %}

<p class="notes-stats">
  <span><strong>{{ note_count }}</strong> {% if note_count == 1 %}note{% else %}notes{% endif %}</span>
  <span><strong>{{ viewer_count }}</strong> interactive viewers</span>
  {% if last_updated %}<span>Updated {{ last_updated | date: '%b %-d, %Y' }}</span>{% endif %}
</p>

<div class="notes-toolbar">
  <nav class="notes-toc" aria-label="Topics">
    {% for section in site.data.notes %}
      <a class="fn-btn notes-pill" href="#{{ section.id }}">
        {{ section.section }} <span class="notes-pill-count">{{ section.notes | size }}</span>
      </a>
    {% endfor %}
  </nav>
  <label class="notes-search" hidden>
    <i class="fa-solid fa-magnifying-glass" aria-hidden="true"></i>
    <span class="sr-only">Filter notes</span>
    <input type="search" placeholder="Filter by title, tag or viewer" autocomplete="off" spellcheck="false">
  </label>
</div>

{% for section in site.data.notes %}
  <section class="notes-section" id="{{ section.id }}">
    <header class="notes-section-head">
      <span class="notes-section-index">{{ forloop.index | prepend: '0' | slice: -2, 2 }}</span>
      <div>
        <h2 class="notes-section-title">{{ section.section }}</h2>
        {% if section.description %}<p class="notes-section-desc">{{ section.description }}</p>{% endif %}
      </div>
    </header>

    <div class="notes-grid">
      {% for note in section.notes %}
        {% if note.viewers %}{% assign viewers = note.viewers | split: ' · ' %}{% else %}{% assign viewers = '' | split: '' %}{% endif %}
        {% assign tag_text = note.tags | join: ' ' %}
        <a
          class="notes-card"
          href="{{ note.url | relative_url }}"
          data-search="{{ note.title | append: ' ' | append: note.summary | append: ' ' | append: note.viewers | append: ' ' | append: tag_text | downcase | escape }}"
        >
          <div class="notes-card-top">
            {% if viewers.size > 0 %}
              <span class="notes-badge"><i class="fa-solid fa-play" aria-hidden="true"></i> {{ viewers.size }} viewers</span>
            {% endif %}
            {% if note.updated %}
              <time class="notes-date" datetime="{{ note.updated | date: '%Y-%m-%d' }}">{{ note.updated | date: '%b %-d, %Y' }}</time>
            {% endif %}
          </div>
          <h3 class="notes-card-title">
            {{ note.title }} <i class="fa-solid fa-arrow-right" aria-hidden="true"></i>
          </h3>
          <p class="notes-card-summary">{{ note.summary }}</p>
          {% if viewers.size > 0 %}
            <ul class="notes-viewers" aria-label="Interactive viewers">
              {% for v in viewers %}<li>{{ v | strip }}</li>{% endfor %}
            </ul>
          {% endif %}
          {% if note.tags %}
            <p class="notes-tags">
              {% for tag in note.tags %}<span>{{ tag }}</span>{% endfor %}
            </p>
          {% endif %}
        </a>
      {% endfor %}
    </div>

  </section>
{% endfor %}

<p class="notes-empty" hidden>No notes match that filter.</p>

<script>
  (() => {
    const box = document.querySelector(".notes-search");
    const input = box && box.querySelector("input");
    if (!input) return;
    box.hidden = false;
    const cards = [...document.querySelectorAll(".notes-card")];
    const sections = [...document.querySelectorAll(".notes-section")];
    const empty = document.querySelector(".notes-empty");
    input.addEventListener("input", () => {
      const terms = input.value.toLowerCase().trim().split(/\s+/).filter(Boolean);
      let shown = 0;
      cards.forEach((c) => {
        const ok = terms.every((t) => c.dataset.search.includes(t));
        c.hidden = !ok;
        if (ok) shown++;
      });
      sections.forEach((s) => (s.hidden = !s.querySelector(".notes-card:not([hidden])")));
      empty.hidden = shown > 0;
    });
  })();
</script>
