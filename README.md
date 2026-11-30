<h1 align="center">Process Page | devChallenges</h1>

<div align="center">
   Solution for a challenge <a href="https://devchallenges.io/challenge/process-page" target="_blank">Process Page</a> from <a href="http://devchallenges.io" target="_blank">devChallenges.io</a>.
</div>

<div align="center">
  <h3>
    <a href="https://victorricci23.github.io/process_page/">
      Demo
    </a>
    <span> | </span>
    <a href="https://victorricci23.github.io/process_page/">
      Solution
    </a>
    <span> | </span>
    <a href="https://devchallenges.io/challenge/process-page">
      Challenge
    </a>
  </h3>
</div>

<!-- TABLE OF CONTENTS -->

## Table of Contents

- [Overview](#overview)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
- [Built with](#built-with)
- [Features](#features)
- [Contact](#contact)
- [Acknowledgements](#acknowledgements)

<!-- OVERVIEW -->

## Overview

![screenshot](design/project-view.png)

Responsive process page created as a solution for the **Process Page** challenge from [devChallenges.io](https://devchallenges.io).

The layout features a header with title and subtitle, followed by four feature cards (Components, Documentation, Design faster, and Customize), each with an icon, a highlighted title with a vertical bar, and descriptive text.

The page adapts to different breakpoints:

- **Mobile**: 1 column
- **Tablet (≥ 1024px)**: 2 columns
- **Desktop (≥ 1280px)**: 4 columns

There is also a decorative background with dashed vertical lines that match the number of columns.

### What I learned

- Using **CSS Custom Properties** (`--columns`) to dynamically control the number of columns and the background line pattern.
- Creating decorative vertical lines with `repeating-linear-gradient` + `mask-image`.
- Responsive layout with **CSS Grid** (`grid-template-columns`) and **Flexbox**.
- Fluid typography using `clamp()`.
- Semantic HTML structure and clean project organization (assets + resources).
- Responsive images with `srcset` and `sizes`.

### Useful resources

- [MDN - CSS Grid](https://css-tricks.com/complete-guide-css-grid-layout/) - For the multi-column layout.
- [MDN - clamp()](https://www.rocketseat.com.br/blog/artigos/post/css-entendendo-a-funcao-clamp) - Fluid typography.
- [MDN - repeating-linear-gradient](https://css-tricks.com/almanac/functions/r/repeating-linear-gradient/) - Decorative background lines.
- [Google Fonts - Red Hat Display](https://fonts.google.com/specimen/Red+Hat+Display) - Font used in the project.

### Built with

- Semantic HTML5 markup
- CSS Custom Properties
- Flexbox
- CSS Grid
- Media Queries
- Google Fonts (Red Hat Display)

## Features

- Fully responsive layout (1 → 2 → 4 columns)
- Decorative background with dashed vertical lines that adapt to the number of columns
- Fluid typography with `clamp()`
- Visual highlight on titles with a purple side bar
- Optimized images using `srcset` and `sizes`
- Clean and well-structured code

## Acknowledgements

- [devChallenges.io](https://devchallenges.io) for the challenge and provided resources.

## Author

- Coded by **Victor C. Ricci**
- GitHub [@victorricci23](https://github.com/victorricci23)
