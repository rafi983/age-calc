# Frontend Mentor - Age calculator app solution

This is a solution to the [Age calculator app challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/age-calculator-app-dF9DFFpj-Q). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View an age in years, months, and days after submitting a valid date through the form
- Receive validation errors if:
  - Any field is empty when the form is submitted
  - The day number is not between 1-31
  - The month number is not between 1-12
  - The year is in the future
  - The date is invalid e.g. 31/04/1991 (there are 30 days in April)
- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Links

- Solution URL: [To be added]
- Live Site URL: [To be added]

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow
- [Vue.js 3](https://vuejs.org/) - JS framework

### What I learned

In this project, I used Vue 3 to build the age calculator, validating complex date edge cases directly from the inputs before computing chronological differences. Using conditional reactive classes for error states also simplified dynamic styling massively.

```js
const daysInMonth = new Date(y, m, 0).getDate();
if (d > daysInMonth) {
  this.errors.day = 'Must be a valid date';
  isValid = false;
}
```

### AI Collaboration

I used GitHub Copilot to quickly brainstorm and build the foundational code of the age calculator UI in Vue 3, accelerating the process of mapping design properties to components.

## Author

- Website - [Rafi Zaman](https://rafizaman.com)
- Frontend Mentor - [@rafi983](https://www.frontendmentor.io/profile/rafi983)
