# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J1697).

## Table of contents

- [Overview](#overview)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

## Overview

### Screenshots

### - Desktop View (Complex Grid)
<img src="./Design_preview/desktop_view.png" width="600" alt="Desktop Design Preview">

### - Mobile View
<img src="./Design_preview/mobile_view.png" width="250" alt="Mobile Design Preview">

### Links

- Solution URL: [https://github.com/nu-amzad/testimonials-grid-section-frontendmentor](https://github.com/nu-amzad/testimonials-grid-section-frontendmentor)
- Live Site URL: [https://testimonial-section-frontendmentor.netlify.app/](https://testimonial-section-frontendmentor.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- Mobile-first workflow
- [Tailwind CSS](https://tailwindcss.com/) - For styling
- [Vite](https://vitejs.dev/) - Development Tool
- **CSS Grid** - For the overall 5-card layout
- **Flexbox** - For internal card content alignment

### What I learned

This project was a major step up in my CSS Grid journey. While my previous project introduced me to Grid, this one required much more precision with `grid-column` and `grid-row` spans to fit all 5 testimonials into the correct asymmetrical layout.

I learned that the most efficient way to build modern UIs is to combine layout systems: using **Grid** to define the "macro" layout (the 5 cards) and **Flexbox** for the "micro" details (the user avatars and headers inside the cards).