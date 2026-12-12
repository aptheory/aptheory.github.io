---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---

{% include base_path %}

<style>
/* Center CV layout and remove empty sidebar gutter */
#main {
  max-width: 920px;
  margin-left: auto;
  margin-right: auto;
}
.archive {
  float: none !important;
  width: 100% !important;
  max-width: 840px;
  margin: 0 auto !important;
  padding: 0 1rem 2rem !important;
}
.archive > .page__title {
  display: none;
}

/* Editorial CV flow — sits natively on the site canvas */
.cv-wrap {
  display: flex;
  flex-direction: column;
  gap: 1.6rem;
  margin-top: 0.25rem;
}

.cv-section {
  scroll-margin-top: 86px;
}

/* Compact Editorial Profile Header */
.cv-header {
  padding-bottom: 1.15rem;
  border-bottom: 1px solid var(--cv-border);
}
.cv-header-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1.1rem;
  flex-wrap: wrap;
}
.cv-identity {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex: 1 1 320px;
}
.cv-avatar {
  width: 88px;
  height: 88px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid var(--cv-border);
  flex-shrink: 0;
}
.cv-name {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font-size: 1.5rem;
  line-height: 1.2;
  letter-spacing: -0.015em;
  color: var(--global-text-color);
}
.cv-headline {
  margin: 0.2rem 0 0.4rem;
  font-size: 0.92rem;
  line-height: 1.4;
  color: var(--cv-muted);
}
.cv-contact-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem 0.85rem;
  font-size: 0.82rem;
  color: var(--cv-muted);
}
.cv-contact-row a {
  color: var(--cv-muted);
}
.cv-contact-row a:hover {
  color: var(--cv-accent);
}
.cv-contact-row i {
  margin-right: 0.28rem;
  color: var(--cv-accent);
}

/* Subtle PDF Download Button */
.cv-pdf-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.45rem 0.9rem;
  border-radius: 6px;
  background: var(--cv-btn-bg);
  color: #ffffff !important;
  font-size: 0.83rem;
  font-weight: 600;
  text-decoration: none !important;
  white-space: nowrap;
  transition: background 0.15s ease;
}
.cv-pdf-btn:hover {
  background: var(--cv-btn-hover);
}

/* Minimal inline section links */
.cv-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem 1rem;
  margin-top: 0.85rem;
  font-size: 0.82rem;
}
.cv-nav a {
  color: var(--cv-muted);
  font-weight: 500;
}
.cv-nav a:hover {
  color: var(--cv-accent);
}

/* Clean Editorial Section Headings */
.cv-section-title {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  margin: 0 0 0.9rem !important;
  padding: 0 0 0.4rem !important;
  border-bottom: 1px solid var(--cv-border) !important;
  font-size: 1.02rem;
  font-weight: 700;
  letter-spacing: 0.01em;
  color: var(--global-text-color);
}
.cv-section-title i {
  color: var(--cv-accent);
  font-size: 0.9rem;
}

/* LinkedIn-inspired Timeline (lightweight, borderless on canvas) */
.cv-timeline {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding-left: 1.15rem;
}
.cv-timeline::before {
  content: "";
  position: absolute;
  left: 3px;
  top: 7px;
  bottom: 7px;
  width: 1.5px;
  background: var(--cv-border);
}
.cv-entry {
  position: relative;
}
.cv-entry::before {
  content: "";
  position: absolute;
  left: -1.15rem;
  top: 6px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--global-bg-color);
  border: 1.5px solid var(--cv-muted);
}
.cv-entry.is-current::before {
  background: var(--cv-accent);
  border-color: var(--cv-accent);
  box-shadow: 0 0 0 3px var(--cv-accent-soft);
}
.cv-entry-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.75rem;
  flex-wrap: wrap;
}
.cv-role {
  font-size: 0.96rem;
  font-weight: 700;
  color: var(--global-text-color);
  line-height: 1.3;
}
.cv-org {
  font-size: 0.87rem;
  color: var(--cv-muted);
  margin-top: 0.08rem;
}
.cv-meta-right {
  display: flex;
  align-items: center;
  gap: 0.45rem;
  flex-wrap: wrap;
  flex-shrink: 0;
}
.cv-location {
  font-size: 0.78rem;
  color: var(--cv-muted);
  white-space: nowrap;
}
.cv-bullets {
  margin: 0.35rem 0 0 !important;
  padding-left: 1.1rem !important;
  font-size: 0.87rem;
  line-height: 1.5;
  color: var(--global-text-color);
}
.cv-bullets li {
  margin-bottom: 0.15rem !important;
}
.cv-bullets li:last-child {
  margin-bottom: 0 !important;
}

/* Compact Skills Chips */
.cv-skills-grid {
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
}
.cv-skill-group {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  flex-wrap: wrap;
}
.cv-skill-label {
  font-size: 0.78rem;
  font-weight: 700;
  color: var(--cv-muted);
  min-width: 96px;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}
.cv-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.38rem;
}
.cv-chip {
  display: inline-flex;
  align-items: center;
  gap: 0.32rem;
  padding: 0.2rem 0.62rem;
  border-radius: 999px;
  font-size: 0.81rem;
  font-weight: 500;
  background: var(--cv-surface-subtle);
  border: 1px solid var(--cv-border);
  color: var(--global-text-color);
}
.cv-chip i {
  color: var(--cv-accent);
  font-size: 0.78rem;
}

/* Publications & Presentations — matches site-wide editorial-row rhythm */
.cv-item-list {
  display: flex;
  flex-direction: column;
}
.cv-item {
  padding: 0.7rem 0.55rem;
  margin: 0 -0.55rem;
  border-bottom: 1px solid var(--cv-border);
  border-radius: 6px;
  transition: background-color 0.15s ease;
}
.cv-item:hover {
  background-color: var(--cv-surface-subtle);
}
.cv-item:last-child {
  border-bottom: none;
}
.cv-item-head {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 0.75rem;
  flex-wrap: wrap;
}
.cv-item-title {
  margin: 0 !important;
  font-size: 0.94rem;
  font-weight: 600;
  line-height: 1.38;
}
.cv-item-title a {
  color: var(--global-text-color);
}
.cv-item-title a:hover {
  color: var(--cv-accent);
}
.cv-item-tags {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.35rem;
  flex-shrink: 0;
}
.cv-item-citation {
  margin: 0.3rem 0 0 !important;
  font-size: 0.82rem;
  line-height: 1.5;
  color: var(--cv-muted);
}
.cv-item-citation strong {
  color: var(--global-text-color);
  font-weight: 700;
}
.cv-doi-link {
  display: inline-flex;
  align-items: center;
  gap: 0.28rem;
  margin-left: 0.45rem;
  font-size: 0.79rem;
  font-weight: 600;
  color: var(--cv-accent);
}

@media (max-width: 640px) {
  .cv-identity {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.7rem;
  }
  .cv-entry-head,
  .cv-item-head {
    flex-direction: column;
    gap: 0.3rem;
  }
  .cv-skill-label {
    min-width: auto;
    width: 100%;
  }
}
</style>

<div class="cv-wrap">

  <!-- Profile Header -->
  <header class="cv-header">
    <div class="cv-header-top">
      <div class="cv-identity">
        <img class="cv-avatar" src="{{ base_path }}/images/{{ site.author.avatar }}" alt="{{ site.author.name }}">
        <div>
          <h1 class="cv-name">{{ site.author.name }}</h1>
          <div class="cv-headline">Doctor of Pharmacy (PharmD) · MPharm Candidate · Chemoinformatics Researcher at <a href="https://qsarlabs.com/" target="_blank" rel="noreferrer">QSAR Labs</a></div>
          <div class="cv-contact-row">
            <span><i class="fas fa-location-dot"></i>{{ site.author.location }}</span>
            <a href="mailto:{{ site.author.email }}"><i class="fas fa-envelope"></i>{{ site.author.email }}</a>
            <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}" target="_blank" rel="noreferrer"><i class="fa-brands fa-linkedin"></i>LinkedIn</a>
            <a href="https://github.com/{{ site.author.github }}" target="_blank" rel="noreferrer"><i class="fa-brands fa-github"></i>GitHub</a>
            <a href="{{ site.author.orcid }}" target="_blank" rel="noreferrer"><i class="ai ai-orcid"></i>ORCID</a>
          </div>
        </div>
      </div>
      <a class="cv-pdf-btn" href="{{ base_path }}/files/cv.pdf" target="_blank" rel="noreferrer">
        <i class="fas fa-file-arrow-down"></i> Download PDF
      </a>
    </div>
    <nav class="cv-nav" aria-label="CV sections">
      <a href="#cv-education">Education</a>
      <a href="#cv-experience">Experience</a>
      <a href="#cv-skills">Skills</a>
      <a href="#cv-publications">Publications</a>
      <a href="#cv-presentations">Presentations</a>
    </nav>
  </header>

  <!-- Education -->
  <section id="cv-education" class="cv-section">
    <h2 class="cv-section-title"><i class="fas fa-graduation-cap"></i> Education</h2>
    <div class="cv-timeline">
      <div class="cv-entry is-current">
        <div class="cv-entry-head">
          <div>
            <div class="cv-role">Master of Pharmacy in Pharmaceutical Sciences</div>
            <div class="cv-org">Khon Kaen University</div>
          </div>
          <div class="cv-meta-right">
            <span class="editorial-pill">Jun. 2026 – Present</span>
            <span class="cv-location">Khon Kaen, Thailand</span>
          </div>
        </div>
      </div>
      <div class="cv-entry">
        <div class="cv-entry-head">
          <div>
            <div class="cv-role">Doctor of Pharmacy (English Program)</div>
            <div class="cv-org">Khon Kaen University</div>
          </div>
          <div class="cv-meta-right">
            <span class="editorial-pill editorial-pill--muted">Jul. 2020 – May 2026</span>
            <span class="cv-location">Khon Kaen, Thailand</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Experience -->
  <section id="cv-experience" class="cv-section">
    <h2 class="cv-section-title"><i class="fas fa-briefcase"></i> Experience</h2>
    <div class="cv-timeline">

      <div class="cv-entry is-current">
        <div class="cv-entry-head">
          <div>
            <div class="cv-role">Research Assistant</div>
            <div class="cv-org">Tarapong Srisongkram Lab (<a href="https://qsarlabs.com/" target="_blank" rel="noreferrer">QSAR Labs</a>), Khon Kaen University</div>
          </div>
          <div class="cv-meta-right">
            <span class="editorial-pill">May 2022 – Present</span>
            <span class="cv-location">Khon Kaen, Thailand</span>
          </div>
        </div>
        <ul class="cv-bullets">
          <li>Built computer vision algorithm for tablet/pill dosage form drug identification.</li>
        </ul>
      </div>

      <div class="cv-entry">
        <div class="cv-entry-head">
          <div>
            <div class="cv-role">Natural Product Research Intern</div>
            <div class="cv-org">Institute of Natural Medicine, University of Toyama</div>
          </div>
          <div class="cv-meta-right">
            <span class="editorial-pill editorial-pill--muted">Sep. 2025 – Nov. 2025</span>
            <span class="cv-location">Toyama, Japan</span>
          </div>
        </div>
        <ul class="cv-bullets">
          <li>Discovered key pharmacophores correlated to curing pancreatic cancer.</li>
        </ul>
      </div>

      <div class="cv-entry">
        <div class="cv-entry-head">
          <div>
            <div class="cv-role">Quality Assurance Intern</div>
            <div class="cv-org">Charoen Bhaesaj Lab Co., Ltd.</div>
          </div>
          <div class="cv-meta-right">
            <span class="editorial-pill editorial-pill--muted">Mar. 2025 – Jul. 2025</span>
            <span class="cv-location">Bangkok, Thailand</span>
          </div>
        </div>
        <ul class="cv-bullets">
          <li>Quality risk management on tablet/capsule dosage forms.</li>
          <li>Root-cause analysis on unit operation and production.</li>
        </ul>
      </div>

      <div class="cv-entry">
        <div class="cv-entry-head">
          <div>
            <div class="cv-role">Web Developer</div>
            <div class="cv-org">The Pharmaceutical Students' Association of Thailand · <a href="https://www.psat-th.org/" target="_blank" rel="noreferrer">psat-th.org</a></div>
          </div>
          <div class="cv-meta-right">
            <span class="editorial-pill editorial-pill--muted">Aug. 2023 – Jul. 2024</span>
            <span class="cv-location">Remote</span>
          </div>
        </div>
        <ul class="cv-bullets">
          <li>Co-founded the web development division and led the web development team.</li>
        </ul>
      </div>

    </div>
  </section>

  <!-- Technical Skills -->
  <section id="cv-skills" class="cv-section">
    <h2 class="cv-section-title"><i class="fas fa-layer-group"></i> Technical Skills</h2>
    <div class="cv-skills-grid">
      <div class="cv-skill-group">
        <span class="cv-skill-label">Languages</span>
        <div class="cv-chips">
          <span class="cv-chip">Thai (Native)</span>
          <span class="cv-chip">English</span>
        </div>
      </div>
      <div class="cv-skill-group">
        <span class="cv-skill-label">Tech Stack</span>
        <div class="cv-chips">
          <span class="cv-chip"><i class="fa-brands fa-python"></i> Python</span>
          <span class="cv-chip"><i class="fas fa-fire"></i> PyTorch</span>
          <span class="cv-chip"><i class="fas fa-brain"></i> TensorFlow</span>
          <span class="cv-chip"><i class="fas fa-table"></i> Pandas</span>
          <span class="cv-chip"><i class="fas fa-database"></i> MySQL</span>
          <span class="cv-chip"><i class="fas fa-file-code"></i> LaTeX</span>
          <span class="cv-chip"><i class="fa-brands fa-git-alt"></i> Git</span>
        </div>
      </div>
    </div>
  </section>

  <!-- Publications -->
  <section id="cv-publications" class="cv-section">
    <h2 class="cv-section-title"><i class="fas fa-book-open"></i> Publications</h2>
    {% assign name_parts = site.author.name | split: " " %}
    {% assign first_initial = name_parts.first | slice: 0, 1 %}
    {% capture derived_short %}{{ name_parts.last }}, {{ first_initial }}.{% endcapture %}
    {% assign highlight_short = site.author.citation_name | default: derived_short %}
    {% assign highlight_full = site.author.name %}
    {% capture bold_short %}<strong>{{ highlight_short }}</strong>{% endcapture %}
    {% capture bold_full %}<strong>{{ highlight_full }}</strong>{% endcapture %}
    <div class="cv-item-list">
      {% for post in site.publications reversed %}
      <article class="cv-item">
        <div class="cv-item-head">
          <h3 class="cv-item-title">
            <a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a>
          </h3>
          <div class="cv-item-tags">
            {% if post.venue %}<span class="editorial-pill">{{ post.venue }}</span>{% endif %}
            {% if post.date %}<span class="editorial-pill editorial-pill--muted">{{ post.date | date: "%Y" }}</span>{% endif %}
          </div>
        </div>
        {% if post.citation %}
        <p class="cv-item-citation">
          {{ post.citation | replace: highlight_short, bold_short | replace: highlight_full, bold_full }}
          {% if post.paperurl %}
          <a class="cv-doi-link" href="{{ post.paperurl }}" target="_blank" rel="noreferrer">
            <i class="fas fa-arrow-up-right-from-square"></i> Paper
          </a>
          {% endif %}
        </p>
        {% endif %}
      </article>
      {% endfor %}
    </div>
  </section>

  <!-- Conference Presentations -->
  <section id="cv-presentations" class="cv-section">
    <h2 class="cv-section-title"><i class="fas fa-chalkboard-user"></i> Conference Presentations</h2>
    <div class="cv-item-list">
      {% for post in site.talks reversed %}
      <article class="cv-item">
        <div class="cv-item-head">
          <h3 class="cv-item-title">
            <a href="{{ base_path }}{{ post.url }}">{{ post.title }}</a>
          </h3>
          <div class="cv-item-tags">
            {% if post.type %}
              {% assign clean_type = post.type | remove: "Presentations" | remove: "presentations" | remove: "Presentation" | remove: "presentation" | strip %}
              {% assign normalized_type = clean_type | replace: ", and ", "|" | replace: ", AND ", "|" | replace: " and ", "|" | replace: " AND ", "|" | replace: " & ", "|" | replace: "/", "|" | replace: ",", "|" %}
              {% assign type_tags = normalized_type | split: "|" %}
              {% for raw_tag in type_tags %}
                {% assign tag = raw_tag | strip %}
                {% if tag != "" %}
                  {% assign first_char = tag | slice: 0, 1 | upcase %}
                  {% assign rest_chars = tag | slice: 1, tag.size %}
                  <span class="editorial-pill">{{ first_char }}{{ rest_chars }}</span>
                {% endif %}
              {% endfor %}
            {% endif %}
            {% if post.date %}<span class="editorial-pill editorial-pill--muted">{{ post.date | date: "%b %Y" }}</span>{% endif %}
          </div>
        </div>
        {% if post.venue %}
        <p class="cv-item-citation">{{ post.venue }}{% if post.location %} · {{ post.location }}{% endif %}</p>
        {% endif %}
      </article>
      {% endfor %}
    </div>
  </section>

</div>
