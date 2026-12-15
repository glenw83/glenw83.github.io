---
layout: page
permalink: /ideal-curves/
title: Ideal lemniscates, butterflies and circular waves
description: Animations of stationary curves for the length-penalised ideal energy, accompanying my AustMS talk on joint work with Shinya Okabe.
nav: false
_styles: |
  .ideal-curve-group, .ideal-curve-film, .ideal-curve-group > span[id] { scroll-margin-top: 6rem; }
  .ideal-curve-group { margin-top: 2rem; }
  .ideal-curve-film { margin: 1rem 0 2.5rem; }
  .ideal-curve-film video { display: block; width: 100%; height: auto; }
  .ideal-curve-film .ideal-curve-file { margin: .5rem 0 0; }
groups:
  - id: four-families
    title: Four families side by side
    description: The top row shows the two lemniscate families. The bottom row shows the even and odd butterfly families, labelled by the number n of times the open quarter meets the vertical axis. Each dot travels the same fraction of its own quarter-arc, so all four reach the central crossing together.
    films:
      - file: four-families
        width: 1040
        height: 780
  - id: lemniscates
    title: The two lemniscate families
    description: >-
      Minimising the energy in two sequences of turning windows gives two families of ideal lemniscates.
      As the number of full turns increases, the remaining turn approaches 135° (3π/4) in one family and 315° (7π/4) in the other.
      The limiting directions differ by a half-turn. In both families the tangent lines at the central crossing approach a right angle.
    films:
      - id: lemniscate-5
        title: The 135° family · case 5
        file: case-05
        description: At 0:20 the tangent points down and to the left at the crossing. Its signed turn is 495.83°, leaving 135.83° after one full revolution.
      - id: lemniscate-3
        title: The 315° family · case 3
        file: case-03
        description: The moving point approaches the crossing from the lower left. The tangent has turned through 316.05° and points 46.05° above the rightward horizontal.
      - id: lemniscate-7
        title: The 315° family with an extra turn · case 7
        file: case-07
        description: An inner loop contributes an extra winding along the first quarter. The tangent turns through 675.72°, leaving 315.72° after one full revolution.
  - id: butterflies
    title: The two butterfly families
    description: >-
      Look at the upper pair of wings. The tips touch the same horizontal line on opposite sides of the vertical axis,
      and the arcs cross on that axis below the tips. Reflection gives the lower pair.
      The two families can be distinguished by counting how many times the open quarter meets the vertical axis,
      before it reaches the central crossing. With an odd count the curvature magnitude has a strict local minimum at the outer starting point.
      With an even count it has a strict local maximum there.
    films:
      - id: butterfly-2
        title: Odd family · case 2
        file: case-02
        description: The quarter crosses the vertical axis once before reaching the origin. The tangent turns through 259.69°. The full butterfly has seven transverse double points, three above the horizontal axis, three below and one at the origin.
      - id: butterfly-4
        title: Even family · case 4
        file: case-04
        description: The quarter meets the vertical axis twice before the origin. The tangent makes a full revolution and reaches the central crossing after a total turn of 431.74°.
      - id: butterfly-6
        title: Odd family with inner loops · case 6
        file: case-06
        revision: four-families
        width: 960
        height: 540
        description: The quarter meets the vertical axis three times before the origin. At 0:08 the film pauses when the tangent has turned through 315°. The moving point is still below the horizontal axis. It reaches the central crossing at 0:21 with a total turn of 610.55°.
  - id: many-looped-stationary-curve
    previous_id: many-looped-butterfly
    title: A many-looped stationary curve
    description: >-
      This numerical solution has a quarter-turn of 1396.52°, or 316.52° after three full turns.
      Watch the tangent reverse its direction of rotation as the dot follows the quarter. The signed curvature changes sign within this arc.
      A butterfly has curvature of one sign along its open quarter.
    films:
      - file: many-looped-butterfly
        revision: four-families
        width: 960
        height: 540
        calculation: Two independent numerical solutions give a signed turn of 7.758437π. A quarter-arc with a cubic tangent angle closes in height at 7.757818π. Both turns lie in the interval (7.75π, 7.76π). With length penalty λ = 1, the closed stationary curve has energy about 126.86. The cubic competitor has energy about 38.35, so the stationary curve cannot minimise the energy in this window.
  - id: circular-waves
    title: Circular waves
    description: Each film counts the revolutions of the unit tangent vector along one reflected shooting cell, the computed arc followed by its reflection. A cell can contain shorter repeats. The tangent vectors at the two endpoints agree. The arrow marked T shows the nonzero displacement between the endpoints. Translating the cell by T gives the next cell of the wave.
    films:
      - id: circular-wave-7
        title: Seven turns in one cell · N = 3
        file: circular-wave-7
        description: At 0:17 the moving point reaches the reflection seam. The tangent vector has made three and a half turns. At 0:31 it completes its seventh turn at the end of the cell. The amber arc shows the start of the next cell.
      - id: circular-wave-31
        title: Thirty-one turns in one cell · N = 15
        file: circular-wave-31
        description: At 0:33 the moving point reaches the reflection seam. The tangent vector has made fifteen and a half turns. It makes another fifteen and a half along the reflected arc. At 1:02 compare the two endpoints of the cell. The amber arc begins at the translated endpoint.
---

Follow the tangent arrow from the outer symmetry point to the central crossing. It starts pointing upwards. The **quarter-turn** is the signed angle through which it rotates on that journey, counting each complete anticlockwise revolution as 360°. The other three quarters of the closed curve follow by symmetry.

{% for group in page.groups %}
<section class="ideal-curve-group" id="{{ group.id }}" aria-labelledby="{{ group.id }}-title">
  {% if group.previous_id %}<span id="{{ group.previous_id }}"></span>{% endif %}
  <h2 id="{{ group.id }}-title">{{ group.title }}</h2>
  <p>{{ group.description }}</p>
  {% for film in group.films %}
  {% assign title = film.title | default: group.title %}
  {% assign media = '/assets/video/ideal-curves/' | append: film.file | relative_url %}
  {% assign revision = film.revision | default: 'tangent-vector' | prepend: '?v=' %}
  <div class="ideal-curve-film"{% if film.id %} id="{{ film.id }}"{% endif %}>
    {% if film.title %}<h3>{{ film.title }}</h3>{% endif %}
    {% if film.description %}<p>{{ film.description }}</p>{% endif %}
    <video controls playsinline preload="none" width="{{ film.width | default: 1280 }}" height="{{ film.height | default: 720 }}" poster="{{ media }}.png{{ revision }}" aria-label="{{ title }}, animated curves">
      <source src="{{ media }}.mp4{{ revision }}" type="video/mp4">
    </video>
    <p class="ideal-curve-file"><a href="{{ media }}.mp4{{ revision }}" aria-label="Open {{ title }} as an MP4">Open the MP4</a></p>
    {% if film.calculation %}<details><summary>How this example was checked</summary><p>{{ film.calculation }}</p></details>{% endif %}
  </div>
  {% endfor %}
</section>
{% endfor %}

The case numbers come from the numerical gallery in [our August 2026 preprint](https://arxiv.org/abs/2608.22396). Its abstract uses the earlier name *butterfly* for the 315° turning window. Both turning-window families are called *lemniscates* here.

**AI disclosure.** I worked with ChatGPT on the text and the animations.
