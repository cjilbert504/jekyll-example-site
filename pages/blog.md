---
layout: page
title: Blog
permalink: /blog/
description: Thoughts on design, development, and building products that last.
---

<div class="page-header">
  <div class="wrapper">
    <p class="section-label">Blog</p>
    <h1>Thoughts & writing</h1>
    <p>On design, engineering, and the craft of building products people actually use.</p>
  </div>
</div>

<section>
  <div class="wrapper">
    <ul class="post-list">
      {% for post in site.posts %}
      <li>
        <span class="post-date">{{ post.date | date: "%b %-d, %Y" }}</span>
        <div>
          <h3><a href="{{ post.url }}">{{ post.title }}</a></h3>
          <p class="post-excerpt">{{ post.excerpt | strip_html | truncate: 160 }}</p>
        </div>
      </li>
      {% endfor %}
    </ul>
  </div>
</section>
