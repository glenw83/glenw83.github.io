---
layout: page
permalink: /ideal-curves/
title: Drawing ideal butterflies and lemniscates
description: Animations for my AustMS talk on the length-penalised ideal energy, from joint work with Shinya Okabe.
nav: false
_styles: |
  .ideal-curve-film { scroll-margin-top: 6rem; margin: 2rem 0 3rem; }
  .ideal-curve-film video { display: block; width: 100%; height: auto; aspect-ratio: 16 / 9; }
  .ideal-curve-film .ideal-curve-file { margin: .5rem 0 0; }
films:
  - id: butterfly-2
    title: The four-winged butterfly · case 2
    file: case-02
    description: The tangent turns through 259.69° on the first quarter. The pen reaches the crossing pointing right, 10.31° below horizontal.
  - id: butterfly-4
    title: The butterfly with inner loops · case 4
    file: case-04
    description: The first quarter carries the tangent through 431.74°. Watch it pass a full revolution and enter the crossing pointing left, 18.26° above horizontal.
  - id: lemniscate-3
    title: Lemniscate · case 3
    file: case-03
    description: A 316.05° turn brings the pen into the crossing from below left, pointing 46.05° above horizontal.
  - id: lemniscate-7
    title: Lemniscate · case 7
    file: case-07
    description: A tighter curl adds a winding before the pen sweeps into the crossing. The tangent turns through 675.72° and arrives pointing 45.72° above the rightward horizontal.
---

The arrow follows the pen and shows which way the tangent points. The turn counter starts at zero with the pen pointing upwards. Each film traces the first quarter of a numerical curve, then completes the other three quarters by symmetry.

{% for film in page.films %}
{% assign media = '/assets/video/ideal-curves/' | append: film.file | relative_url %}
<section class="ideal-curve-film" id="{{ film.id }}" aria-labelledby="{{ film.id }}-title">
  <h2 id="{{ film.id }}-title">{{ film.title }}</h2>
  <p>{{ film.description }}</p>
  <video controls playsinline preload="none" width="1280" height="720" poster="{{ media }}.png" aria-label="{{ film.title }}, animated drawing">
    <source src="{{ media }}.mp4" type="video/mp4">
  </video>
  <p class="ideal-curve-file"><a href="{{ media }}.mp4" aria-label="Open {{ film.title }} as an MP4">Open the MP4</a></p>
</section>
{% endfor %}

The case numbers refer to the numerical gallery in [our paper on stationary curves for the length-penalised ideal energy](https://arxiv.org/abs/2608.22396).
