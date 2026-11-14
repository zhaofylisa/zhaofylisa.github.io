---
title: 'Projects'
date: 2024-05-19
type: landing

design:
  # Section spacing
  spacing: '5rem'

# Page sections
sections:
  # Custom block: layouts/partials/blox/project-filter.html
  # Each project sets `research_areas:` in its front matter; one button is made per area.
  - block: project-filter
    content:
      title: Projects
      folder: project
      # Button order (areas not listed here are added after these automatically)
      areas:
        - Speech motor control
        - Computational modeling
        - Prosody & meaning
    design:
      columns: 3
      fill_image: false
---
