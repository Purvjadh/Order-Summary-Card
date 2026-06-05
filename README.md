# Frontend Mentor - Order Summary Card Solution

This is a solution to the [Order summary card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/order-summary-component-QlPmajDUj).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

---

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the component depending on their device's screen size
- See hover and active states for interactive elements

### Screenshot

![Order Summary Card Solution](./design/Screenshot_One.png)
![Order Summary Card Solution](./design/Screenshot_two.png)

### Links

- Solution URL: [solution URL here](https://github.com/Purvjadh/Order-Summary-Card/blob/main/style.css)
- Live Site URL: [live site URL here](https://order-summary-card-by-purva.netlify.app/)

---

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (variables)
- Flexbox
- Mobile-first workflow
- Google Fonts (Red Hat Display)

### What I learned

**CSS Custom Properties (Variables)**

Defining reusable values in `:root` so I only need to change a value in one place:

```css
:root {
  --clr-secondary-blue: hsl(245, 75%, 52%);
  --fw-black: 900;
  --font-family: "Red Hat Display", sans-serif;
}
```

**Centering with Flexbox and viewport units**

Using `min-height: 100dvh` on `main` with flexbox to perfectly center the card on any screen:

```css
main {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100dvh;
}
```

**Targeting specific children with pseudo-classes**

Using `:first-child` and `:last-child` to style individual elements without adding extra classes:

```css
.annual__plan__div p:first-child {
  font-weight: var(--fw-black);
  color: var(--clr-neutral-dark-blue);
}

.annual__plan__div p:last-child {
  font-weight: var(--fw-bold);
}
```

**Active states for interactivity**

```css
.button:active {
  background-color: hsl(245, 100%, 71%);
}
```

### Continued development

- I want to get more comfortable with responsive design using media queries
- I want to practice more Flexbox and start learning CSS Grid
- I want to learn how to use `rem` units consistently instead of mixing `px` and `em`
- I want to understand how to write cleaner, more organized CSS

### AI Collaboration

I used Claude (by Anthropic) during this project as a learning companion.

- **How I used it:** I asked concept-level questions when I got stuck — things like why `height: 100%` wasn't working, the difference between `width` and `max-width`, and what pseudo-classes and pseudo-elements are.
- **What worked well:** Getting visual explanations and diagrams for confusing concepts like the box model, `vh` vs `dvh`, and stacking context.
- **What I made sure to do:** Write all the code myself. I used AI to understand concepts, not to generate solutions.

---

## Author

- Frontend Mentor - [@purvajadhav](https://www.frontendmentor.io/profile/purvajadhav)
- Name - Purva Jadhav