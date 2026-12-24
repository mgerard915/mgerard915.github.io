---
layout: page
title: Research
permalink: /research/
description: 
nav: true
nav_order: 1
horizontal: false
---

## Research projects

Duplicate `_projects/project-template.md` for each project, then replace its title, permalink, description, keywords, image, and details. Set `published: true` when you are ready for it to appear here.

{% assign research_projects = site.projects | sort: "importance" %}
{% for project in research_projects %}
  <div style="display: flex; flex-wrap: wrap; align-items: flex-start; gap: 1.5rem; border: 1px solid var(--global-divider-color, #ccc); border-radius: 0.75rem; padding: 1rem; margin-bottom: 1.5rem;">
    {% if project.image_side == "left" and project.img %}
      <img src="{{ project.img | relative_url }}" alt="{{ project.title | escape }}" style="flex: 0 1 15rem; width: 100%; max-width: 15rem; height: auto;">
    {% endif %}
    <div style="flex: 1 1 18rem; min-width: 0;">
      <h2><a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a></h2>
      <p>{{ project.description | escape }}</p>
      {% if project.tags %}
        <p><strong>Keywords:</strong>
          {% for tag in project.tags %}
            {{ tag | escape }}{% unless forloop.last %} ·{% endunless %}
          {% endfor %}
        </p>
      {% endif %}
    </div>
    {% if project.image_side != "left" and project.img %}
      <img src="{{ project.img | relative_url }}" alt="{{ project.title | escape }}" style="flex: 0 1 15rem; width: 100%; max-width: 15rem; height: auto;">
    {% endif %}
  </div>
{% endfor %}
