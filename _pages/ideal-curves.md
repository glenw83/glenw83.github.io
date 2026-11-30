---
layout: page
permalink: /ideal-curves/
title: Drawing ideal butterflies, lemniscates and circular waves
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
    description: At 0:32 the pen reaches the crossing. Its signed turn is 1396.52°, which leaves 316.52° after three full turns. The pen points 46.52° above horizontal, just 1.52° past the dashed target ray.
    calculation: Two independent numerical solutions of the stationary quarter-arc equation give the butterfly a total signed turn of 7.758437π over its first quarter. An arc with a cubic tangent angle closes exactly in height at a turn of 7.757818π. Both turns lie in the interval (7.75π, 7.76π). With length penalty λ = 1, the full butterfly has energy about 126.86 and the closed curve built from the cubic has energy about 38.35. Thus the butterfly is a numerical critical point whose energy exceeds the minimum over this interval.
  - id: lemniscate-5
    title: A lemniscate near 3π/4 · case 5
    file: case-05
    description: At 0:20 the pen arrives pointing down-left. Its turn is 495.83°, or 135.83° after removing a full revolution. The dashed ray shows the target of 135°.
  - id: butterfly-2
    title: The four-winged butterfly · case 2
    file: case-02
    description: The tangent turns through 259.69° on the first quarter. The pen reaches the crossing pointing right, 10.31° below horizontal.
  - id: butterfly-4
    title: The butterfly with inner loops · case 4
    file: case-04
    description: The first quarter carries the tangent through 431.74°. Watch it pass a full revolution and enter the crossing pointing left, 18.26° above horizontal.
  - id: butterfly-6
    title: A butterfly passing 315° mid-stroke · case 6
    file: case-06
    description: At 0:10 the turn reaches 315° while the pen is still winding below the axis. At 0:24 it reaches the crossing with a turn of 610.55°, or 250.55° modulo 360°.
  - id: lemniscate-3
    title: Lemniscate · case 3
    file: case-03
    description: A 316.05° turn brings the pen into the crossing from below left, pointing 46.05° above horizontal.
  - id: lemniscate-7
    title: Lemniscate · case 7
    file: case-07
    description: A tighter curl adds a winding before the pen sweeps into the crossing. The tangent turns through 675.72° and arrives pointing 45.72° above the rightward horizontal.
wave_films:
  - id: circular-wave-7
    title: Seven turns in one cell · N = 3
    file: circular-wave-7
    description: At 0:17 the pen reaches the reflection seam after three and a half turns. At 0:31 it finishes its seventh turn. Follow the amber curl as the next cell begins.
  - id: circular-wave-31
    title: Thirty-one turns in one cell · N = 15
    file: circular-wave-31
    description: At 0:33 the tangent has made fifteen and a half turns. It makes another fifteen and a half on the reflected arc. At 1:02 compare the two ends of the cell, then watch the amber curl start the next one.
---

In the butterfly and lemniscate films, the pen starts pointing up. Follow its arrow to the central crossing, where we measure the signed change in tangent direction along the first quarter. A full revolution adds 360° to that turn and leaves the final direction unchanged. Each of these films then completes the closed curve by symmetry.

For each sufficiently large integer n, the existence theorem gives critical curves whose first-quarter turns lie in small intervals centred at 2πn + 3π/4 for lemniscates and 2πn + 7π/4 for butterflies. These centres correspond to 135° and 315° modulo 360°. The gallery also groups examples by their drawn shape. In particular, the lemniscates in cases 3 and 7 have endpoint turns close to 315° modulo 360°.

**AI disclosure.** I wrote this page and the code for its animations together with ChatGPT-6.2 Astra.

{% assign galleries = 'films,wave_films' | split: ',' %}
{% for gallery in galleries %}
{% assign heading = 'h2' %}
{% if gallery == 'wave_films' %}
<p>The butterfly and lemniscate case numbers refer to the numerical gallery in <a href="https://arxiv.org/abs/2608.22396">our paper on stationary curves for the length-penalised ideal energy</a>.</p>
<h2 id="circular-waves">Circular waves</h2>
<p>Each film counts the tangent turns over one reflected shooting cell, the arc we computed followed by its reflection. This cell can contain shorter repeats. By the end the tangent points in its starting direction again, but the pen tip has moved. The arrow marked <i>T</i> shows the displacement from the start of this cell to the start of the next.</p>
{% assign heading = 'h3' %}
{% endif %}
{% for film in page[gallery] %}
{% assign media = '/assets/video/ideal-curves/' | append: film.file | relative_url %}
<section class="ideal-curve-film" id="{{ film.id }}" aria-labelledby="{{ film.id }}-title">
  <{{ heading }} id="{{ film.id }}-title">{{ film.title }}</{{ heading }}>
  <p>{{ film.description }}</p>
  <video controls playsinline preload="none" width="1280" height="720" poster="{{ media }}.png" aria-label="{{ film.title }}, animated drawing">
    <source src="{{ media }}.mp4" type="video/mp4">
  </video>
  <p class="ideal-curve-file"><a href="{{ media }}.mp4" aria-label="Open {{ film.title }} as an MP4">Open the MP4</a></p>
  {% if film.calculation %}<details><summary>How this example was checked</summary><p>{{ film.calculation }}</p></details>{% endif %}
</section>
{% endfor %}
{% endfor %}
