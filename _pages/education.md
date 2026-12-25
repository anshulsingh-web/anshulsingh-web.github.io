---
layout: page
permalink: /education/
title: Education
nav: true
nav_order: 2

# ==========================================================
# EDIT ONLY THIS PART
# - Write your text between the "quotes".
# - Paste links between the quotes after link:
# - Leave link: "" if you do not want a link.
# - To add an entry, copy a whole block (from "-" downwards)
#   and keep the same spacing.
# ==========================================================

education:
  - degree: "Research Student"
    institute: "Indian Institute of Technology Bombay"
    link: "https://www.iitb.ac.in/"
    years: "December 2026 - Present"
    details: ""

  - degree: "M.Sc. Mathematics"
    institute: "Indian Institute of Technology Delhi"
    link: "https://home.iitd.ac.in/"
    years: "2024 - 2026"
    details: ""

  - degree: "B.Sc. (Hons.) Mathematics"
    institute: "DDUC, University of Delhi"
    link: "https://www.du.ac.in/"
    years: "2021 - 2024"
    details: ""

exams:
  - name: "UGC-NET (Statistics)"
    link: ""
    year: "2026"
    result: ""

  - name: "IIT JAM (Mathematics)"
    link: ""
    year: "2024"
    result: ""

# ==========================================================
# STOP EDITING HERE (the code below is the page design)
# ==========================================================
---

<style>
.edu-grid { display: grid; grid-template-columns: 3fr 2fr; gap: 2.5rem; }
.edu-item { border-left: 3px solid var(--global-theme-color); padding-left: 1rem; margin-bottom: 1.5rem; }
.edu-item h4, .exam-card h5 { margin-bottom: 0.25rem; }
.edu-item p, .exam-card p { margin-bottom: 0.15rem; }
.edu-date { color: var(--global-text-color-light); font-size: 0.9rem; }
.exam-card { border: 1px solid var(--global-divider-color); border-radius: 8px; padding: 0.9rem 1rem; margin-bottom: 1rem; }
.exam-result { color: var(--global-theme-color); font-weight: 600; }
@media (max-width: 768px) { .edu-grid { grid-template-columns: 1fr; } }
</style>

<div class="edu-grid">
<div>
<h3>Academic Background</h3>
{% for item in page.education %}
<div class="edu-item">
<h4>{{ item.degree }}</h4>
<p>{% if item.link != "" %}<a href="{{ item.link }}" target="_blank" rel="noopener">{{ item.institute }}</a>{% else %}{{ item.institute }}{% endif %}</p>
<p class="edu-date">{{ item.years }}</p>
{% if item.details != "" %}<p>{{ item.details }}</p>{% endif %}
</div>
{% endfor %}
</div>

<div>
<h3>National Level Examinations</h3>
{% for exam in page.exams %}
<div class="exam-card">
<h5>{% if exam.link != "" %}<a href="{{ exam.link }}" target="_blank" rel="noopener">{{ exam.name }}</a>{% else %}{{ exam.name }}{% endif %}</h5>
{% if exam.result != "" %}<p class="exam-result">{{ exam.result }}</p>{% endif %}
<p class="edu-date">{{ exam.year }}</p>
</div>
{% endfor %}
</div>
</div>
