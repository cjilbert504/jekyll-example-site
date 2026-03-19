---
layout: default
---

<div class="hero">
  <div class="wrapper">
    <p class="section-label">Welcome to Meridian Studio</p>
    <h1>We build things<br>people love to use.</h1>
    <p>A small, focused design and development studio. We work with founders and teams to turn ambitious ideas into polished digital products.</p>
    <a href="/pages/services/" class="btn">Our Services</a>
    <a href="/pages/contact/" class="btn btn-outline">Get in Touch</a>
  </div>
</div>

<section>
  <div class="wrapper">
    <p class="section-label">What we do</p>
    <h2>End-to-end product craft</h2>
    <p>From early concept sketches to production-ready code, we cover the full stack of product creation.</p>
    <div class="cards">
      <div class="card">
        <div class="card-icon">🎨</div>
        <h3>UI/UX Design</h3>
        <p>Intuitive interfaces grounded in real user research and refined through rapid iteration.</p>
      </div>
      <div class="card">
        <div class="card-icon">⚙️</div>
        <h3>Web Development</h3>
        <p>Clean, maintainable code built on modern frameworks. Performance and accessibility by default.</p>
      </div>
      <div class="card">
        <div class="card-icon">📱</div>
        <h3>Mobile Apps</h3>
        <p>Cross-platform applications that feel native on every device — iOS and Android.</p>
      </div>
      <div class="card">
        <div class="card-icon">🚀</div>
        <h3>Launch Strategy</h3>
        <p>We help you get to market faster with phased rollouts, analytics setup, and growth fundamentals.</p>
      </div>
    </div>
  </div>
</section>

<section>
  <div class="wrapper">
    <p class="section-label">Recent writing</p>
    <h2>From the blog</h2>
    <ul class="post-list">
      {% for post in site.posts limit:3 %}
      <li>
        <span class="post-date">{{ post.date | date: "%b %-d, %Y" }}</span>
        <div>
          <h3><a href="{{ post.url }}">{{ post.title }}</a></h3>
          <p class="post-excerpt">{{ post.excerpt | strip_html | truncate: 120 }}</p>
        </div>
      </li>
      {% endfor %}
    </ul>
  </div>
</section>
