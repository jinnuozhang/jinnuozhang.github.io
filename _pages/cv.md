---
layout: splash
title: "CV"
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---

{% assign publications = site.publications | sort: "date" | reverse %}

<div class="cv-page">
  <section class="cv-hero" aria-labelledby="cv-title">
    <div class="cv-hero__copy">
      <p class="cv-eyebrow">Academic profile</p>
      <h1 id="cv-title">Curriculum Vitae</h1>
      <p>
        Associate Professor at Shandong Agricultural University, working at the
        intersection of plant sensing, AI, and precision agriculture.
      </p>
    </div>
    <div class="cv-hero__links">
      <a href="mailto:jnzhang@sdau.edu.cn">Email <span aria-hidden="true">↗</span></a>
      <a href="https://scholar.google.com.hk/citations?user=gvtK77UAAAAJ&amp;hl=en" target="_blank" rel="noopener">Google Scholar <span aria-hidden="true">↗</span></a>
      <a href="{{ '/publications/' | relative_url }}">Publications <span aria-hidden="true">→</span></a>
    </div>
  </section>

  <div class="cv-layout">
    <aside class="cv-sidebar">
      <section class="cv-side-card">
        <p class="cv-kicker">Current position</p>
        <h2>Associate Professor</h2>
        <p class="cv-side-card__place">College of Agronomy<br>Shandong Agricultural University</p>
        <p class="cv-side-card__meta">Since 2024 · Tai'an, Shandong</p>
      </section>

      <section class="cv-side-card">
        <p class="cv-kicker">Research interests</p>
        <div class="cv-interests">
          <span>Smart agriculture</span>
          <span>Plant phenotyping</span>
          <span>Deep learning</span>
          <span>Hyperspectral imaging</span>
          <span>Multispectral imaging</span>
          <span>Precision crop management</span>
        </div>
      </section>

      <section class="cv-side-card">
        <p class="cv-kicker">Education</p>
        <div class="cv-education-item">
          <strong>Ph.D.</strong>
          <span>Zhejiang University</span>
          <small>2022</small>
        </div>
        <div class="cv-education-item">
          <strong>B.S.</strong>
          <span>Huazhong Agricultural University</span>
          <small>2017</small>
        </div>
      </section>
    </aside>

    <main class="cv-main">
      <section class="cv-section">
        <div class="cv-section__heading">
          <p class="cv-kicker">Experience</p>
          <h2>Academic appointments</h2>
        </div>

        <article class="cv-timeline-item">
          <div class="cv-timeline-item__date">2024 — Present</div>
          <div>
            <h3>Associate Professor</h3>
            <p class="cv-timeline-item__place">Shandong Agricultural University · College of Agronomy</p>
            <p>Research on intelligent crop sensing, plant phenotyping, and data-driven nutrient management.</p>
          </div>
        </article>

        <article class="cv-timeline-item">
          <div class="cv-timeline-item__date">2022 — 2024</div>
          <div>
            <h3>Postdoctoral Associate</h3>
            <p class="cv-timeline-item__place">Purdue University · ABE Plant Sensor Lab</p>
            <ul>
              <li>Developed hyperspectral image processing methods.</li>
              <li>Designed and managed greenhouse and field experiments.</li>
              <li>Built deep-learning models for plant phenotyping.</li>
            </ul>
            <p class="cv-supervisor">Supervisor: Professor <a href="https://scholar.google.com.hk/citations?hl=en&amp;user=rt8TzCkAAAAJ">Jian Jin</a></p>
          </div>
        </article>
      </section>

      <section class="cv-section">
        <div class="cv-section__heading">
          <p class="cv-kicker">Expertise</p>
          <h2>Research &amp; technical skills</h2>
        </div>
        <div class="cv-skill-grid">
          <article class="cv-skill-card">
            <i class="fas fa-flask" aria-hidden="true"></i>
            <h3>Research</h3>
            <p>Experimental design, field and greenhouse studies, data analysis, and scientific interpretation.</p>
          </article>
          <article class="cv-skill-card">
            <i class="fas fa-code" aria-hidden="true"></i>
            <h3>Computing</h3>
            <p>Python, machine learning, deep learning, data visualization, cleaning, and Git.</p>
          </article>
          <article class="cv-skill-card">
            <i class="fas fa-pen-nib" aria-hidden="true"></i>
            <h3>Communication</h3>
            <p>Scientific writing, editing, oral presentation, and interdisciplinary collaboration.</p>
          </article>
          <article class="cv-skill-card">
            <i class="fas fa-lightbulb" aria-hidden="true"></i>
            <h3>Problem solving</h3>
            <p>Critical analysis, evidence-based decisions, and continuous technical learning.</p>
          </article>
        </div>
      </section>

      <section class="cv-section cv-section--publications">
        <div class="cv-section__heading cv-section__heading--row">
          <div>
            <p class="cv-kicker">Selected output</p>
            <h2>Publications</h2>
          </div>
          <a href="{{ '/publications/' | relative_url }}">View all <span aria-hidden="true">→</span></a>
        </div>

        <div class="cv-publication-list">
          {% for post in publications limit: 6 %}
            <a class="cv-publication-item" href="{{ post.url | relative_url }}">
              <span class="cv-publication-item__year">{{ post.date | date: "%Y" }}</span>
              <span class="cv-publication-item__title">{{ post.title }}</span>
              <span class="cv-publication-item__venue">{{ post.venue }}</span>
            </a>
          {% endfor %}
        </div>
      </section>
    </main>
  </div>
</div>
