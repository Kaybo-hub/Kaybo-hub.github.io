---
layout: single
author_profile: true
title: "Kayin's Portfolio"
excerpt: "Developer specializing in backend systems, AI integration, and cross-platform applications."
---

Hi, I'm Kayin! I'm a developer with experience across Fullstack development,
AI/LLM integration, desktop and game development, and computer vision. I enjoy
working across the stack and picking up new tools as the project demands. My current focus is working on projects that interest me.

## What I Do

- **Backend Development** - Building server-side systems and APIs
- **AI & LLM Integration** - Implementing intelligent behaviour in fictional scenarios
- **Desktop Applications** - Building native cross-platform apps with Rust & Tauri
- **Game Development** - Scripting and AI systems in Unity
- **Computer Vision** - Face recognition and machine learning clustering techniques

## Featured Projects

<div class="entries-grid">
  {% for project in site.projects %}
    <div class="grid__item">
      <article class="archive__item">
        {% if project.header.teaser %}
          {% if project.title == "Rustems" %}
            <div class="archive__item-teaser"
                 style="max-height: none; height: auto; overflow: visible;">
              <img
                src="{{ project.header.teaser | relative_url }}"
                alt="{{ project.title }}"
                style="width: 100%; height: auto; max-height: none; object-fit: contain;">
            </div>
          {% else %}
            <div class="archive__item-teaser">
              <img src="{{ project.header.teaser | relative_url }}" alt="{{ project.title }}">
            </div>
          {% endif %}
        {% endif %}
        <h2 class="archive__item-title">
          <a href="{{ project.url | relative_url }}">{{ project.title }}</a>
        </h2>
        <p class="archive__item-excerpt">{{ project.excerpt | strip_html }}</p>
      </article>
    </div>
  {% endfor %}
</div>