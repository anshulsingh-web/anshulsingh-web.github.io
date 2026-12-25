---
layout: about
title: About me
permalink: /
subtitle: Research Student, <a href="https://www.iitb.ac.in/" target="_blank" rel="noopener noreferrer">Indian Institute of Technology Bombay</a>
  
profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  
selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---
I am currently a <em>Research Student</em> at the <a href="https://www.som.iitb.ac.in/" target="_blank" rel="noopener noreferrer">Shailesh J. Mehta School of Management (SJMSOM), IIT Bombay.

During my master's at IIT Delhi, I worked under <a href="https://sites.google.com/view/joshineeraj" target="_blank" rel="noopener noreferrer">Dr. Neeraj Joshi</a> on statistical methods for middle-censored data and more broadly, problems involving missing and masked data. A part of that work has been published in the <em>Journal of Statistical Computation and Simulation</em> and can be viewed <a href="https://www.tandfonline.com/doi/full/10.1080/00949655.2026.2695930" target="_blank" rel="noopener noreferrer">here</a>.

My broad research interests are  statistical learning, probabilistic machine learning and missing data. I am also interested in the mathematical foundations of learning and the development of reliable learning systems for the applications of business and operations. I also have a growing interest in Imprecise probability theory, especially its connections with modern statistical learning and AI.

<canvas id="bg-net" aria-hidden="true" style="position:fixed; inset:0; width:100%; height:100%; pointer-events:none; z-index:0; opacity:0.25;"></canvas>
<script>
(function () {
  var c = document.getElementById("bg-net");
  if (!c || window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
  var x = c.getContext("2d"), mouse = { x: -999, y: -999 }, dots = [];
    var symbols = [
    "P(Y<X)", "[Lᵢ, Rᵢ]",            // reliability and middle censoring
    "X_mis", "NA",                    // missing and masked data
    "p(θ|D)", "ELBO",                 // probabilistic machine learning
    "R(f)", "argmin",                 // statistical learning theory
    "P̲(A)", "P̄(A)",                   // imprecise probability
    "min cᵀx", "E[cost]",              // business and operations
     "N(0,1)", "P(Y<X)"
  ];
  function size() {
    c.width = window.innerWidth;
    c.height = window.innerHeight;
    dots = [];
    for (var i = 0; i < Math.min(90, c.width / 18); i++) {
      dots.push({ x: Math.random() * c.width, y: Math.random() * c.height,
        vx: Math.random() * 0.4 - 0.2, vy: Math.random() * 0.4 - 0.2,
        s: i % 3 ? null : symbols[(i / 3) % symbols.length] });
    }
  }
  function line(a, b, max) {
    if (Math.hypot(a.x - b.x, a.y - b.y) < max) {
      x.beginPath(); x.moveTo(a.x, a.y); x.lineTo(b.x, b.y); x.stroke();
    }
  }
    function curve() {
    function yAt(k, shift, height) {
      var z = (k - c.width * shift) / (c.width / 9);
      return c.height - 50 - height * Math.exp(-z * z / 2);
    }
    [[0.45, 170], [0.55, 120]].forEach(function (p) {
      x.beginPath();
      for (var k = 0; k <= c.width; k += 4) {
        if (k) x.lineTo(k, yAt(k, p[0], p[1])); else x.moveTo(k, yAt(k, p[0], p[1]));
      }
      x.stroke();
    });
    x.save();
    x.globalAlpha = 0.3;
    for (var k = 0; k <= c.width; k += 14) {
      x.beginPath(); x.moveTo(k, yAt(k, 0.45, 170)); x.lineTo(k, yAt(k, 0.55, 120)); x.stroke();
    }
    x.restore();
  }
  function draw() {
    var color = getComputedStyle(document.documentElement).getPropertyValue("--global-theme-color").trim();
    x.clearRect(0, 0, c.width, c.height);
    x.fillStyle = x.strokeStyle = color;
    x.font = "20px serif";
    curve();
    dots.forEach(function (d, i) {
      d.x += d.vx; d.y += d.vy;
      if (d.x < 0 || d.x > c.width) d.vx *= -1;
      if (d.y < 0 || d.y > c.height) d.vy *= -1;
      if (d.s) x.fillText(d.s, d.x, d.y);
      else { x.beginPath(); x.arc(d.x, d.y, 2, 0, 7); x.fill(); }
      for (var j = i + 1; j < dots.length; j++) line(d, dots[j], 100);
      line(d, mouse, 170);
    });
    requestAnimationFrame(draw);
  }
  window.addEventListener("resize", size);
  window.addEventListener("mousemove", function (e) { mouse.x = e.clientX; mouse.y = e.clientY; });
  size();
  draw();
})();
</script>
