---
layout: page
title: Replace with your project title
description: Write a short summary for the Research page here.
permalink: /research/project-template/
published: false
importance: 1
category: research
img: /assets/img/projects/project-placeholder.svg
image_side: right
tags:
  - sample keyword
  - another keyword
---

<div markdown="1" style="display: flex; flex-wrap: wrap; align-items: flex-start; gap: 1.5rem;">
  {% if page.image_side == "left" %}
    <img src="{{ page.img | relative_url }}" alt="{{ page.title | escape }}" style="flex: 0 1 15rem; width: 100%; max-width: 15rem; height: auto;">
  {% endif %}
  <div style="flex: 1 1 18rem; min-width: 0;">

## Project overview

Replace this text with a detailed description of your project. You can use normal Markdown here for paragraphs, lists, and headings.

  </div>
  {% unless page.image_side == "left" %}
    <img src="{{ page.img | relative_url }}" alt="{{ page.title | escape }}" style="flex: 0 1 15rem; width: 100%; max-width: 15rem; height: auto;">
  {% endunless %}
</div>
