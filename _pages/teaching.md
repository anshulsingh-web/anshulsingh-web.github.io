---
layout: page
title: Teaching
permalink: /teaching/
nav: true
nav_order: 3

# ==========================================================
# EDIT ONLY THIS PART
# - Write your text between the "quotes".
# - Leave link: "" if you do not want a link.
# - To add a course, copy a whole block (from "-" downwards)
#   and keep the same spacing.
# ==========================================================

courses:
  - course: "MTL5004: Computer Programming"
    period: "July 2025 - Nov 2025"
    instructor: "Dr. Neeraj Joshi"
    link: "https://sites.google.com/view/joshineeraj/home?authuser=0"

  - course: "MTL5001: Algebra"
    period: "July 2025 - Nov 2025"
    instructor: "Dr. Ekata Saha"
    link: "https://sites.google.com/site/ekatamath/home?authuser=0"

# ==========================================================
# STOP EDITING HERE (the code below is the page design)
# ==========================================================
---

<style>
.teach-item { border-left: 3px solid var(--global-theme-color); padding-left: 1rem; margin-bottom: 1.5rem; }
.teach-item h4 { margin-bottom: 0.25rem; }
.teach-item p { margin-bottom: 0.15rem; }
.teach-date { color: var(--global-text-color-light); font-size: 0.9rem; }
</style>

<h3>Teaching Assistantship</h3>
{% for item in page.courses %}
<div class="teach-item">
<h4>{{ item.course }}</h4>
<p>Instructor: {% if item.link != "" %}<a href="{{ item.link }}" target="_blank" rel="noopener">{{ item.instructor }}</a>{% else %}{{ item.instructor }}{% endif %}</p>
<p class="teach-date">{{ item.period }}</p>
</div>
{% endfor %}

{% include page_bg.liquid theme="teaching" %}
