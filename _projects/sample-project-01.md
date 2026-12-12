---
title: "Sample Project 01"
date: 2026-12-12
category: "Category"
spec: "Meta / Spec"
summary: "Short summary displayed on the home page showcase card and at the top of the project page."
thumbnail: "/assets/media/projects/sample-project-01/cover.svg"
---

## Overview

Write your project description in standard Markdown. Every `.md` file added to `_projects/` automatically appears as a card on the home page and generates its own page.

## Photos & Plots

Drop images into `assets/media/projects/sample-project-01/` and embed them with standard Markdown:

![Sample hardware diagram or plot](/assets/media/projects/sample-project-01/cover.svg)
*Caption text can be placed directly underneath in italics.*

## Measurement Table

| Parameter | Target | Measured | Notes |
| :--- | :--- | :--- | :--- |
| Parameter A | 10.00 mV | 9.98 mV | Room temperature |
| Parameter B | < 5 ppm | 2.1 ppm | 1000-sample average |

## Firmware / Script Snippet

```c
// Code blocks are styled automatically
uint32_t read_adc_sample(void) {
    return SPI1->DR;
}
```
