---
layout: page
permalink: /notes/
title: blog
description: Study notes with interactive viewers, grouped by topic.
nav: true
nav_order: 4
---

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&display=swap" rel="stylesheet">

<div class="notes-page">
  <div class="notes-main">

    <details class="notes-itoc" open>
      <summary>Contents</summary>
      <ol class="notes-olist">
        {% for section in site.data.notes %}
          {% assign sec = forloop.index %}
          <li class="l2"><a href="#{{ section.id }}">{{ sec }} {{ section.section }}</a></li>
          {% for note in section.notes %}
            <li class="l3"><a href="#{{ note.url | split: '/' | last }}">{{ sec }}.{{ forloop.index }} {{ note.title }}</a></li>
          {% endfor %}
        {% endfor %}
      </ol>
    </details>

    <label class="notes-search" hidden>
      <i class="fa-solid fa-magnifying-glass" aria-hidden="true"></i>
      <span class="sr-only">Filter notes</span>
      <input type="search" placeholder="Filter notes" autocomplete="off" spellcheck="false">
    </label>

    {% for section in site.data.notes %}
      {% assign sec = forloop.index %}
      <section class="notes-section" id="{{ section.id }}">
        <h2 class="notes-section-title">
          <span class="notes-secnum">{{ sec }}</span>{{ section.section }}<a class="notes-pil" href="#{{ section.id }}" aria-label="Link to this section">¶</a>
        </h2>
        {% if section.description %}<p class="notes-section-desc">{{ section.description }}</p>{% endif %}

        <ol class="notes-list">
          {% for note in section.notes %}
            {% assign tag_text = note.tags | join: ' ' %}
            <li>
              <a
                class="notes-card"
                id="{{ note.url | split: '/' | last }}"
                href="{{ note.url | relative_url }}"
                data-search="{{ note.title | append: ' ' | append: note.summary | append: ' ' | append: note.viewers | append: ' ' | append: tag_text | downcase | escape }}"
              >
                <span class="notes-num">{{ sec }}.{{ forloop.index }}</span>
                <span class="notes-body">
                  <span class="notes-card-title">{{ note.title }}</span>
                  <span class="notes-card-summary">{{ note.summary }}</span>
                  <span class="notes-card-foot">
                    <span class="notes-tags">{{ note.tags | join: ' · ' }}</span>
                    {% if note.updated %}
                      <time class="notes-date" datetime="{{ note.updated | date: '%Y-%m-%d' }}">{{ note.updated | date: '%b %-d, %Y' }}</time>
                    {% endif %}
                  </span>
                </span>
              </a>
            </li>
          {% endfor %}
        </ol>
      </section>
    {% endfor %}

    <p class="notes-empty" hidden>No notes match that filter.</p>

  </div>

  <aside class="notes-outline" aria-label="Contents">
    <div class="notes-ol-h">Contents</div>
    <ol class="notes-olist">
      {% for section in site.data.notes %}
        {% assign sec = forloop.index %}
        <li class="l2"><a href="#{{ section.id }}">{{ sec }} {{ section.section }}</a></li>
        {% for note in section.notes %}
          <li class="l3"><a href="#{{ note.url | split: '/' | last }}">{{ sec }}.{{ forloop.index }} {{ note.title }}</a></li>
        {% endfor %}
      {% endfor %}
    </ol>
  </aside>
</div>

<script>
  (() => {
    const box = document.querySelector(".notes-search");
    const input = box && box.querySelector("input");
    if (input) {
      box.hidden = false;
      const cards = [...document.querySelectorAll(".notes-card")];
      const sections = [...document.querySelectorAll(".notes-section")];
      const empty = document.querySelector(".notes-empty");
      input.addEventListener("input", () => {
        const terms = input.value.toLowerCase().trim().split(/\s+/).filter(Boolean);
        let shown = 0;
        cards.forEach((c) => {
          const ok = terms.every((t) => c.dataset.search.includes(t));
          c.parentElement.hidden = !ok;
          if (ok) shown++;
        });
        sections.forEach((s) => (s.hidden = !s.querySelector("li:not([hidden])")));
        empty.hidden = shown > 0;
      });
    }
    // highlight the outline entry for what is on screen, as on the note pages
    const links = [...document.querySelectorAll(".notes-outline a")];
    const targets = links.map((a) => document.getElementById(a.getAttribute("href").slice(1))).filter(Boolean);
    const spy = () => {
      let cur = targets[0] && targets[0].id;
      for (const t of targets) if (t.getBoundingClientRect().top < 140) cur = t.id;
      links.forEach((a) => a.classList.toggle("on", a.getAttribute("href") === "#" + cur));
    };
    addEventListener("scroll", spy, { passive: true });
    spy();
  })();
</script>
