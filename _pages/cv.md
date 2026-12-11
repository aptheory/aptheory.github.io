---
layout: archive
title: "Thanawat Piyasawetkul"
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---

{% include base_path %}
<style>
.cv-section { margin-top: 2em; }
.cv-role { font-weight: bold; }
.cv-org { color: #555; }
.cv-date { font-style: italic; color: #888; }
.cv-pub-title { font-weight: 500; }
.cv-pub-meta { font-size: 0.95em; color: #888; margin-left: 8px; }
</style>
---

## Education

* Jun. 2026 – Present: **Master of Pharmacy in Pharmaceutical Sciences**, Khon Kaen University (Khon Kaen, Thailand)
* Jul. 2020 – May 2026: **Doctor of Pharmacy (English Program)**, Khon Kaen University (Khon Kaen, Thailand)

## Work experience

* May 2022 – Present: **Research Assistant**
  * @Tarapong Srisongkram Lab ([QSAR Labs](https://qsarlabs.com/)), Khon Kaen University (Khon Kaen, Thailand)
  * Built computer vision algorithm for tablet/pill dosage form drug identification

* Sep. 2025 – Nov. 2025: **Natural Product Research Intern**
  * @Institute of Natural Medicine, University of Toyama (Toyama, Japan)
  * Discovered key pharmacophores correlated to curing pancreatic cancer

* Mar. 2025 – Jul. 2025: **Quality Assurance Intern**
  * @Charoen Bhaesaj Lab Co., Ltd. (Bangkok, Thailand)
  * Quality risk management on tablet/capsule dosage forms
  * Root-cause analysis on unit operation and production

* Aug. 2023 – Jul. 2024: **Web Developer**
  * @The Pharmaceutical Students' Association of Thailand (Remote)
  * Co-founded the web development division
  * Led a team of web development
  * [Visit the official PSAT website](https://www.psat-th.org/)

## Skills
* **Languages:** Thai (native), English
* **Tech Stacks:** <i class="fa-brands fa-python"></i> Python (PyTorch, TensorFlow, Pandas), <i class="fa-solid fa-database fa-sm"></i> MySQL, LaTeX, Git

## Publications
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

## Conference Presentations
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html %}
  {% endfor %}</ul>