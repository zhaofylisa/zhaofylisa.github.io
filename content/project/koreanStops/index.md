---
title: 'Temporal Localization of Morphologically-Conditioned Stop Categories in Korean: A Computational Approach'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - Chloe Dokyung Kwon
  - admin

share: false
date: '2026-05-11T00:00:00Z'
doi: '10.1121/2.0002357'

# Schedule page publish date (NOT publication's date).
# publishDate: '2017-01-01T00:00:00Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
# publication_types: ['paper-conference']

# Publication name and optional abbreviated publication name.
publication: In *Proceedings of Meetings on Acoustics*
# publication_short: In *ICW*

# Summary. An optional shortened abstract.
summary: Using BiLSTM classifiers to locate when and where Korean stop category information appears in the acoustic signal, and how compound tensification reduces its distinctiveness.

# Research areas: drive the filter buttons on the Research page (a project can have several)
research_areas:
  - Computational modeling

tags:
  - Computational modeling
  - Phonological categories


# Display this page in the Featured widget?
featured: false

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

url_pdf: "uploads/koreanStops/Kwon_Zhao_2026_POMA.pdf"
# url_code: 'https://github.com/HugoBlox/hugo-blox-builder'
# url_dataset: 'https://github.com/HugoBlox/hugo-blox-builder'
# url_poster: ''
# url_project: ''
# url_slides: "uploads/koreanStops/slides.pdf"
# url_source: 'https://github.com/HugoBlox/hugo-blox-builder'
# url_video: 'https://youtube.com'

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  # caption: 'Image credit: [**Unsplash**](https://unsplash.com/photos/pLCdAaMFLTE)'
  focal_point: ''
  preview_only: true

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []
  # - example

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: ""
---

<sup> - <a href="https://chloedkkwon.github.io/">Chloe Dokyung Kwon</a> & <strong>Fengyue Lisa Zhao</strong> (2026). <a href="https://doi.org/10.1121/2.0002357">Temporal localization of morphologically conditioned stop categories in Korean: A computational approach. Proc. Mtgs. Acoust. 61, 022003 (2026)</a>. </sup>

<p class="copyright-notice">Copyright 2026 Author(s). This article is distributed under a <a href="https://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution (CC BY) License</a>. The following article appeared in C. D. Kwon and F. L. Zhao, Proc. Mtgs. Acoust. 61, 022003 (2026) and may be found at <a href="https://doi.org/10.1121/2.0002357">https://doi.org/10.1121/2.0002357</a>.</p>


## Motivation
The difference between Korean plain and tense consonants in the word-medial position is subtle because a process called compound tensification allows underlyingly plain stops to surface as tense at compound boundaries. To determine when and where category-related information is present in the acoustic signal, we used deep neural network-based classification.

## Method
BiLSTM classifiers were trained on MFCCs extracted across morphological and phonological contexts, using two types of input manipulations relative to stop onset: (1) varying the duration of a window extending rightward, and (2) shifting the center of a fixed-duration window to different temporal positions. Models classified each window into one of the Korean stops. We evaluated performance using classification accuracy and confusion rates.

## Results
Results show that category-related information emerges both earlier and later than predicted by standard assumptions. Importantly, confusion rates are higher in compounds than in simplex nouns, particularly in post-sonorant contexts, mirroring patterns observed in human perception data and suggesting reduced acoustic distinctiveness under compound tensification. These findings demonstrate that this method of input manipulations can localize category-related information in time and reveal how phonological and morphological context shape its availability, with model confusions that are linguistically interpretable and convergent with human perception.

<figure>
  <img src="/uploads/koreanStops/accuracy_by_window_center.png"/>
  <figcaption>Figure 1. Classification accuracy as a function of window center relative to closure onset (ms) for plain (P) and tense (P*) stops in simplex nouns and compounds, in (a) V_V and (b) S_V contexts. Shaded bands show variability; the dashed horizontal line marks chance. Bars below each panel show the average timing of segmental intervals (before, pre, closure, release, vowel, after) for each condition.</figcaption>
</figure>
