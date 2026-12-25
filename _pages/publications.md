---
layout: page
permalink: /publications/
title: Publications
description: Published work and preprints.
nav: true
nav_order: 2
---

<!-- Entries come from your .bib file. Add or edit papers there, not here. -->

<style>
.publications ol.bibliography li { border-left: 3px solid var(--global-theme-color); padding-left: 1rem; margin-bottom: 1.5rem; }
.publications ol.bibliography li .title { font-weight: 700; margin-bottom: 0.25rem; }
.publications ol.bibliography li .title a { color: inherit; }
.publications ol.bibliography li .title a:hover { color: var(--global-theme-color); }
.publications ol.bibliography li .periodical { color: var(--global-text-color-light); font-size: 0.9rem; }
.publications ol.bibliography li .links { margin-top: 0.4rem; }
</style>

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

<script>
document.querySelectorAll(".publications ol.bibliography li").forEach(function (entry) {
  var left = entry.querySelector(".abbr");
  if (left && !left.textContent.trim() && !left.querySelector("img, video, figure")) {
    left.style.display = "none";
    var main = left.nextElementSibling;
    if (main) {
      main.style.flex = "0 0 100%";
      main.style.maxWidth = "100%";
    }
  }
  var title = entry.querySelector(".title");
  var link = entry.querySelector('.links a[href*="doi.org"]') || entry.querySelector('.links a[href^="http"], .links a[href$=".pdf"]');
  if (!title || !link || title.querySelector("a")) return;
  var a = document.createElement("a");
  a.href = link.href;
  a.target = "_blank";
  a.rel = "noopener";
  while (title.firstChild) a.appendChild(title.firstChild);
  title.appendChild(a);
});
</script>

{% include page_bg.liquid theme="publications" %}
