---
layout: archive
title: CV
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download a pdf version here](http://wolfdanny.github.io/files/CV.pdf)

# Work

- Research Associate, Imperial College London, 2023 - Present

# Education

- PhD in Applied Mathematics, University of Leeds, 2023
- BSc in Mathematics, Pontificia Universidad Javeriana, 2018

# Experience

- Secondments

  - St Jude Children’s Research Hospital (09/2019–11/2019, 06/2022)

- Workshops

  - SISMID, University of Washington, Seattle, USA
    - Pathogen Evolution, Selection, and Immunity
  - SISBID, University of Washington, Seattle, USA
    - Supervised Methods for Statistical Machine Learning
    - Visualization of Biomedical Big Data
  - Fundamentals of Deep Learning, NVidia Deep Learning Institute, UK
  - QuanTII Complementary Skill Workshop, University of Leeds, Leeds, UK
  - RNA-Seq workshop, University of Leeds, Leeds, UK

# Computing Skills

| General | Programming languages |
| :-----: | :-------------------: |
|   Git   |        Python         |
| GitHub  |      Mathematica      |
|  LaTeX  |          C++          |
|         |           R           |

# Publications

<ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

# Talks

<ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html %}
  {% endfor %}</ul>

# Teaching

<ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
