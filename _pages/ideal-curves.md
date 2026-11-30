---
layout: page
permalink: /ideal-curves/
title: Ideal butterflies, lemniscates and circular waves
description: Animations for my AustMS talk on the length-penalised ideal energy, from joint work with Shinya Okabe.
nav: false
_styles: |
  .ideal-curve-film { scroll-margin-top: 6rem; margin: 2rem 0 3rem; }
  #circular-waves { scroll-margin-top: 6rem; }
  .ideal-curve-film video { display: block; width: 100%; height: auto; aspect-ratio: 16 / 9; }
  .ideal-curve-film .ideal-curve-file { margin: .5rem 0 0; }
films:
  - id: many-looped-butterfly
    title: A many-looped butterfly near 7π/4
    file: many-looped-butterfly
    description: At 0:32 the moving point reaches the crossing. The tangent vector has turned through 1396.52°, or 316.52° after subtracting three full turns. It points 46.52° above the rightward horizontal, just 1.52° beyond the dashed target ray.
    calculation: Two independent numerical solutions of the stationary quarter-arc equation give the butterfly a total signed turn of 7.758437π over its first quarter. An arc with a cubic tangent angle closes exactly in height at a turn of 7.757818π. Both turns lie in the interval (7.75π, 7.76π). With length penalty λ = 1, the full butterfly has energy about 126.86 and the closed curve built from the cubic has energy about 38.35. Thus the butterfly is a numerical critical point whose energy exceeds the minimum over this interval.
  - id: lemniscate-5
    title: A lemniscate near 3π/4 · case 5
    file: case-05
    description: At 0:20 the moving point reaches the crossing with the tangent vector pointing down and to the left. Its signed turn is 495.83°, or 135.83° modulo 360°. The dashed ray marks the direction corresponding to a turn of 135° from the initial upward tangent vector.
  - id: butterfly-2
    title: The four-winged butterfly · case 2
    file: case-02
    description: The tangent vector turns through 259.69° along the first quarter. At the crossing it points 10.31° below the rightward horizontal.
  - id: butterfly-4
    title: The butterfly with inner loops · case 4
    file: case-04
    description: The tangent vector completes a full revolution before the moving point reaches the crossing. Its total turn there is 431.74°, and it points 18.26° above the leftward horizontal.
  - id: butterfly-6
    title: The tangent vector turns through 315° before the crossing · butterfly case 6
    file: case-06
    description: At 0:10 the tangent vector has turned through 315° and the moving point is still below the axis. At 0:24 the point reaches the crossing. The signed turn there is 610.55°, or 250.55° modulo 360°.
  - id: lemniscate-3
    title: Lemniscate · case 3
    file: case-03
    description: The moving point approaches the crossing from the lower left. The tangent vector has turned through 316.05° and points 46.05° above the rightward horizontal at the crossing.
  - id: lemniscate-7
    title: Lemniscate · case 7
    file: case-07
    description: An inner loop contributes an extra winding along the first quarter. At the crossing the tangent vector has turned through 675.72° and points 45.72° above the rightward horizontal.
wave_films:
  - id: circular-wave-7
    title: Seven turns in one cell · N = 3
    file: circular-wave-7
    description: At 0:17 the moving point reaches the reflection seam. The tangent vector has made three and a half turns. At 0:31 it completes its seventh turn at the end of the cell. The amber arc shows the start of the next cell.
  - id: circular-wave-31
    title: Thirty-one turns in one cell · N = 15
    file: circular-wave-31
    description: At 0:33 the tangent vector has made fifteen and a half turns. It makes another fifteen and a half along the reflected arc. At 1:02 compare the two endpoints of the cell. The amber arc begins at the translated endpoint.
---

In each film, an arrow shows the unit tangent vector at the moving point on the curve. If γ(s) is the position at arclength s, this vector is γ′(s). For the butterflies and lemniscates it initially points upwards. At the first visit to the central crossing, we read the signed angle through which the vector has turned along the first quarter of the curve. Each full anticlockwise revolution contributes 360°. The remaining three quarters follow by symmetry.

For each sufficiently large integer n, the existence theorem gives critical curves whose first-quarter turns lie in small intervals centred at 2πn + 3π/4 for lemniscates and 2πn + 7π/4 for butterflies. These centres correspond to 135° and 315° modulo 360°. The gallery also groups examples by their shape. In particular, the lemniscates in cases 3 and 7 have endpoint turns close to 315° modulo 360°.

**AI disclosure.** I wrote this page and the code for its animations together with ChatGPT-6.2 Astra.

{% assign galleries = 'films,wave_films' | split: ',' %}
{% assign revision = '?v=tangent-vector' %}
{% for gallery in galleries %}
{% assign heading = 'h2' %}
{% if gallery == 'wave_films' %}
<p>The butterfly and lemniscate case numbers refer to the numerical gallery in <a href="https://arxiv.org/abs/2608.22396">our paper on stationary curves for the length-penalised ideal energy</a>.</p>
<h2 id="circular-waves">Circular waves</h2>
<p>Each film counts the revolutions of the unit tangent vector along one reflected shooting cell, the computed arc followed by its reflection. A cell can contain shorter repeats. The tangent vectors at the two endpoints agree. The arrow marked <i>T</i> shows the nonzero displacement between the endpoints. Translating the cell by <i>T</i> gives the next cell of the wave.</p>
{% assign heading = 'h3' %}
{% endif %}
{% for film in page[gallery] %}
{% assign media = '/assets/video/ideal-curves/' | append: film.file | relative_url %}
<section class="ideal-curve-film" id="{{ film.id }}" aria-labelledby="{{ film.id }}-title">
  <{{ heading }} id="{{ film.id }}-title">{{ film.title }}</{{ heading }}>
  <p>{{ film.description }}</p>
  <video controls playsinline preload="none" width="1280" height="720" poster="{{ media }}.png{{ revision }}" aria-label="{{ film.title }}, animated curve">
    <source src="{{ media }}.mp4{{ revision }}" type="video/mp4">
  </video>
  <p class="ideal-curve-file"><a href="{{ media }}.mp4{{ revision }}" aria-label="Open {{ film.title }} as an MP4">Open the MP4</a></p>
  {% if film.calculation %}<details><summary>How this example was checked</summary><p>{{ film.calculation }}</p></details>{% endif %}
</section>
{% endfor %}
{% endfor %}
