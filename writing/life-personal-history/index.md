---
layout: default
title: "Life & Personal History."
description: "Personal history, memories and first-person accounts that preserve the experiences behind the writer and his work."
---

<div class="pw-home">
  <section class="pw-hero pw-hero-single"><div class="pw-hero-copy">
    <p class="pw-eyebrow">Othello Archive / Life & Personal History</p><h1>Life & Personal History.</h1>
    <p class="pw-hero-lead">Personal history, memories and first-person accounts that preserve the experiences behind the writer and his work.</p>
    <div class="pw-actions">
      <a class="pw-button" href="{{ '/writing/' | relative_url }}">Browse all Othello sections →</a>
      <a class="pw-button pw-button-secondary" href="{{ '/' | relative_url }}">Othello home</a>
    </div>
  </div></section>
  <section class="pw-section" aria-labelledby="section-reading">
    <div class="pw-section-head"><div><p class="pw-eyebrow">Original writing and resources.</p><h2 id="section-reading">Latest in Life & Personal History.</h2></div></div>
    {% assign project_section_path = page.path | remove: '/index.md' | append: '/' %}
    {% assign project_section_posts = '' | split: '' %}
    {% for post in site.posts %}{% if post.path contains project_section_path %}{% assign project_section_posts = project_section_posts | push: post %}{% endif %}{% endfor %}
    {% assign project_section_posts = project_section_posts | sort: 'date' | reverse %}
    {% if project_section_posts.size > 0 %}
      <div class="pw-article-grid">{% for post in project_section_posts %}
        <article class="pw-article-card"><span class="pw-article-mode">Othello · Life & Personal History</span><h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>{% if post.description %}<p>{{ post.description | escape }}</p>{% elsif post.excerpt %}<p>{{ post.excerpt | strip_html | truncate: 150 }}</p>{% endif %}<a class="pw-read-link" href="{{ post.url | relative_url }}">Read more →</a></article>
      {% endfor %}</div>
    {% else %}<p class="pw-section-intro"> Countless stories are waiting to be told and valuable life lessons worth remembering and sharing. I ask only for your patience as I gradually revisit, recall and record the experiences that have shaped my life. Every memory has a story, and every story has something worth preserving.</p>{% endif %}
  </section>
</div>
