## alt text for image accessibility

`![](elephant.png){fig-alt="Alt text"}`

<https://quarto.org/docs/authoring/markdown-basics.html#links-images>

In quarto, the alt text is specified by `fig-alt`.  You may be expecting the text in `[]` to be the
`alt` text, but it is actually going to be the caption.

## description that spans more than one line

As the description may span multiple lines, use the `>` syntax to specify a block scalar in yaml.

<https://quarto-tdg.org/yaml.html#long-strings>

We want to use the folded block scalar syntax in the right.

<img width="767" alt="image" src="https://github.com/user-attachments/assets/5fc1b340-7be3-41a8-8f0e-10661ce9dbee" />

## `image-alt` for thumbnail image

Specify `alt` text for thumbnail images with `image-alt` in the yaml top section.

```yaml
---
title: "Unlocking Chemical Volatility: How the volcalc R Package is Streamlining Scientific Research"
aliases: 
  - "/blog/2024/09/23/unlocking-chemical-volatility-how-the-volcalc-r-package-is-streamlining-scientific-research"
description: > 
  "Kristina Riemer, director of the CCT Data Science Team at the University 
  of Arizona, and Eric Scott, Scientific Programmer and Educator in the CCT Data Science Team, 
  the developers behind the volcalc package, discuss the motivation and development of this 
  innovative tool designed to automate the calculation of chemical compound volatilities. "
author: "R Consortium"
image: "volcalc.webp"
image-alt: "banner for unlocking chemical volatility with volcalc"
date: "09/23/2024"
---
```

## alias to old wordpress blog

The yaml can also contain `aliases` that redirect to the path of the old WordPress blog.  This will help with posts that were published published in 2024 or earlier.

## Adding Categories

* Add categories under author in the header information.
* Use this format: categories: [R/Medicine 2025, Clinical Research]

Example:

```yaml
---
title: "Identifying Measles Immunity Gaps in the US: A Comprehensive Analysis by Iko Musa"
unpublished: true
description: "Explore Iko Musa's student competition-winning analysis on US measles immunity gaps using R tools at R/Medicine 2025!"
author: "R Consortium"
categories: [R/Medicine 2025, Epidemiology]
image: "thumbnail-iko-musa-student-competition-winner.png"
image-alt: "Identifying Measles Immunity Gaps in the US: A Comprehensive Analysis by Iko Musa"
date: "06/19/2025"
---
```


## Categories
* r/medicine 2026
* r/medicine 2025
* r/medicine 2024
* r+ai 2025
* risk 2026
* ai
* software development
* insurance/risk
* finance
* pharma → industry/business-focused posts
* clinical research → academic/methodological content
* healthcare → broader, including systems, policy, public health
* epidemiology
* environment
* geomapping
* lgbtq+
* women in tech
* isc
* working groups
* top level projects
* submissions → this is specific to the effort to use r to submit research to the fda
* rugs
* announcements
* events
* members
* asia
* africa
* eu
* middle east
* south america
* north america
* supply chain
