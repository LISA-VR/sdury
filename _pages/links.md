---
layout: page
permalink: /links/
title: Links
description: Software I maintain, my research profiles and my datasets.
nav: true
nav_order: 6
---

## MPEG

- [Reference View Synthesizer (RVS)](https://gitlab.com/mpeg-i-visual/rvs): the MPEG-I view synthesis reference software.
- [MPEG Lenslet Video Coding (LVC)](https://gitlab.com/mpeg-lenslet-video-coding): public repositories of the MPEG lenslet video coding activity.

## Research profiles

- [Google Scholar](https://scholar.google.com/citations?user=FqPM5OQAAAAJ)
- [ORCID](https://orcid.org/0000-0003-1667-8177)
- [ResearchGate](https://www.researchgate.net/profile/Sarah-Dury-3)

## Datasets ([Zenodo](https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Fachada%2C%20Sarah%22&l=list&p=1&s=10&sort=bestmatch))

{% assign multiview = "5055543|ULB ToysTable|2021|https://dipot.ulb.ac.be/dspace/bitstream/2013/277818/3/34_final.pdf;5960227|ULB ChocoFountainBxl|2022|https://dipot.ulb.ac.be/dspace/bitstream/2013/277818/3/34_final.pdf;16317040|PaintUnicorn: Multi-view video dataset|2025|https://dipot.ulb.ac.be/dspace/bitstream/2013/398085/3/PaintUnicorn.pdf" | split: ";" %}
{% assign plenoptic = "14728982|Plenoptic 2.0 - Synthetic datasets - Cubes and Shapes|2025|;14728848|Plenoptic 2.0: RayTrix R32 and RayTrix R8 - 3D Scanner: Photoneo PhoXi S - Boat|2025|;12721988|Plenoptic 2.0 - RayTrix R5 and RayTrix R8 - Cards - Calibration and Multiview|2024|;12663778|Plenoptic 2.0 - RayTrix R8 and RayTrix R32 - Stereo View Video Sequence: TempleBoatGiant|2024|https://lisa-vr.github.io/PlenoSfM/;5054213|RabbitStamp Test Sequence|2021|https://lisa-vr.github.io/PlenoCalib/;12546959|ULB Plenoptic 2.0 Raytrix R8 Video with Single Moving Camera: DeerComplexToys, part 1|2024|" | split: ";" %}
{% assign nonlambertian = "17750680|ULB Bunny dataset|2025|https://lisa-vr.github.io/FailingToReflect/;5048270|Magritte Sphere Video|2021|https://lisa-vr.github.io/NonLambertianDIBR/;5048265|Magritte Sphere|2021|https://lisa-vr.github.io/NonLambertianDIBR/;5048275|Transparent Magritte Test Sequence|2021|https://lisa-vr.github.io/NonLambertianDIBR/;5048262|Mirror Magritte Torus Test Sequence|2021|https://lisa-vr.github.io/NonLambertianDIBR/" | split: ";" %}
{% assign groups = "Multiview,Plenoptic,Non-Lambertian" | split: "," %}

{% for group in groups %}

### {{ group }}

<div class="datasets">
  {% case group %}
    {% when "Multiview" %}{% assign items = multiview %}
    {% when "Plenoptic" %}{% assign items = plenoptic %}
    {% else %}{% assign items = nonlambertian %}
  {% endcase %}
  {% for item in items %}
    {% assign f = item | split: "|" %}
    <div class="dataset">
      <a href="https://zenodo.org/records/{{ f[0] }}">
        <img src="{{ '/assets/img/datasets/zenodo-' | append: f[0] | append: '.jpg' | relative_url }}" alt="{{ f[1] }}" loading="lazy">
      </a>
      <div>
        <a href="https://zenodo.org/records/{{ f[0] }}">{{ f[1] }}</a>
        <div class="dataset-meta">
          Zenodo, {{ f[2] }}
          {% if f[3] %}<a href="{{ f[3] }}" class="btn btn-sm z-depth-0" role="button">Paper</a>{% endif %}
        </div>
      </div>
    </div>
  {% endfor %}
</div>
{% endfor %}

<style>
  .datasets { display: flex; flex-direction: column; gap: 1rem; margin-bottom: 1.5rem; }
  .dataset { display: flex; gap: 1rem; align-items: center; }
  .dataset img { width: 160px; height: 100px; object-fit: cover; border-radius: 6px; flex-shrink: 0; }
  .dataset-meta { font-size: 0.875rem; opacity: 0.8; margin-top: 0.25rem; }
  @media (max-width: 480px) { .dataset img { width: 110px; height: 70px; } }
</style>
