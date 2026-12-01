---
layout: splash
title: "Publications"
permalink: /publications/
author_profile: false
---

{% assign publications = site.publications | sort: "date" | reverse %}

<div class="publications-page">
  <section class="publications-hero" aria-labelledby="publications-title">
    <div>
      <p class="publications-eyebrow">Research output</p>
      <h1 id="publications-title">Publications</h1>
      <p class="publications-hero__lead">
        Peer-reviewed research on plant phenotyping, spectral imaging,
        machine learning, and precision crop management.
      </p>
    </div>
    <div class="publications-hero__actions">
      <span class="publications-count">{{ publications | size }} journal papers</span>
      <a href="https://scholar.google.com.hk/citations?user=gvtK77UAAAAJ&amp;hl=en" target="_blank" rel="noopener">Google Scholar <span aria-hidden="true">↗</span></a>
    </div>
  </section>

  <section class="publication-section" aria-labelledby="article-list-title">
    <div class="publication-section__heading">
      <div>
        <p class="publications-kicker">Peer-reviewed articles</p>
        <h2 id="article-list-title">Journal publications</h2>
      </div>
      <span>Newest first</span>
    </div>

    <div class="publication-list">
      {% for post in publications %}
        <article class="publication-entry">
          <div class="publication-entry__year">{{ post.date | date: "%Y" }}</div>
          <div class="publication-entry__body">
            <p class="publication-entry__journal">{{ post.venue }}</p>
            <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
            {% if post.excerpt and post.excerpt != "" %}
              <p class="publication-entry__excerpt">{{ post.excerpt | strip_html | truncate: 230 }}</p>
            {% endif %}
            <div class="publication-entry__links">
              <a href="{{ post.url | relative_url }}">Details <span aria-hidden="true">→</span></a>
              {% if post.paperurl %}
                <a href="{{ post.paperurl }}" target="_blank" rel="noopener">Paper <span aria-hidden="true">↗</span></a>
              {% endif %}
            </div>
          </div>
        </article>
      {% endfor %}
    </div>
  </section>
</div>
