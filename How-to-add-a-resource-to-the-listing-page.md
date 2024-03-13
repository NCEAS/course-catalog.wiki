## Where do resources live?

All resources are included on the website's [listing page](https://nceas.github.io/course-catalog/) (which is just a Quarto blog!).

## How do I add a resource?

Each catalog item should be added as a "blog post" following these steps:

1. create a new subdirectory inside the `materials/` folder; name it using the convention, `TEAMACRONYM-short-name` (e.g. `MEDS-shiny` / `LH-shiny` / `LTER-shiny`); the name of this folder will become the slug for the published page (e.g. <https://nceas.github.io/course-catalog/materials/MEDS-shiny/>
2. add a file named, `index.qmd`, to your new subdirectory (whatever content added here will be visible on your material's page); the YAML and contents of your `index.qmd` file should look similar to this (see the resulting [rendered page](https://nceas.github.io/course-catalog/posts/MEDS-shiny/)):

```
---
title: "Intro to Shiny (EDS 430)"
description: "a short course on building, customizing, and deploying interactive dashboards using R `{shiny}`"
author: "MEDS"
categories: [MEDS, short-course, website, slides, Shiny, R]
---

## Workshop Materials

<br>

<!-- This syntax adds a hyperlinked fontawesome icon + text description for the resource & source code. Text is made larger and centered on the page. We can definitely change this (e.g. turn these into buttons, create a bullet point list, etc.) -->

::: {.center-text .body-text-l}
[{{< fa window-maximize title="a web browser" >}} course website](https://ucsb-meds.github.io/EDS-430-Intro-to-Shiny/){target="_blank"} & [{{< fa brands github title="The GitHub octocat icon" >}} source code](https://github.com/UCSB-MEDS/EDS-430-Intro-to-Shiny){target="_blank"}
:::

## Abstract

abstract text here

```