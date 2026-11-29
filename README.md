# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK).

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Links

- Solution URL: https://github.com/physis9009/four-card-feature-section.git
- Live Site URL: https://physis9009.github.io/four-card-feature-section/

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

- Using the `box-shadow` property to create a "floating" effect: a vertical offset of 15px and blur radius of 30px, combined with a negative spread radius of -10px to shrink the shadow range, preventing it from spreading too much and keeping the edges clean.

```css
.card {
  box-shadow: 0 15px 30px -10px rgba(76, 128, 172, 0.25); /* 垂直向下偏移 15px、模糊半径 30px，形成"悬浮感"，扩展半径-10px，收缩阴影范围，避免阴影向四周扩散太多，让边缘更干净。 */
}
```
