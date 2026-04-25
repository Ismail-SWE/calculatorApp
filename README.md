# calculatorApp

# JavaScript Calculator

A simple and clean calculator built with vanilla HTML, CSS, and JavaScript.

### Screenshot

![Calculator Screenshot](./screenshot.png)

## Table of contents

- [Overview](#overview)
  - [Features](#features)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

---

## Overview

### Features

Users are able to:

- Perform basic arithmetic operations: addition, subtraction, multiplication, and division
- See the result instantly by pressing the `=` button
- Clear the display with the `C` button
- See an `Error` message when an invalid expression is entered

### Links

- Solution URL: [GitHub](https://github.com/Ismail-SWE/calculator)
- Live Site URL: [GitHub Pages](https://ismail-swe.github.io/calculatorApp/)

---

## My process

### Built with

- Semantic HTML5 markup
- CSS Flexbox (for centering the calculator)
- CSS Grid (for the button layout)
- Vanilla JavaScript (DOM manipulation)
- Inline event handlers (`onclick`)

### What I learned

#### 1. CSS Grid for button layout

I used `grid-template-columns: repeat(4, 1fr)` to create a clean 4-column button layout. `repeat(4, 1fr)` means "4 columns, each taking equal space."

```css
#keys {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  padding: 25px;
}
```

#### 2. Centering with Flexbox

To center the calculator both horizontally and vertically on the page, I used `flexbox` on the `body` with `min-height: 100vh` so the layout doesn't break on smaller screens.

```css
body {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

#### 3. HTML `readonly` attribute

The display input uses `readonly` so the user cannot type into it directly — they can only interact through the buttons.

```html
<input id="display" readonly />
```

#### 4. Inline `onclick` event handlers

Instead of adding event listeners in JavaScript for each button, I used inline `onclick` attributes. This way, a single function handles all buttons by receiving different arguments.

```html
<button onclick="appendToDisplay('7')">7</button>
<button onclick="appendToDisplay('+')">+</button>
```

#### 5. `eval()` for calculation

The `eval()` function is a built-in JavaScript function that evaluates a string as a mathematical expression and returns the result.

```javascript
display.value = eval(display.value);
// "5+3*2" → 11
```

#### 6. `try / catch` for error handling

If the user enters an invalid expression, `eval()` throws an error. I used `try/catch` to catch this error and show `"Error"` on the display instead of crashing the app.

```javascript
function calculate() {
  try {
    display.value = eval(display.value);
  } catch (error) {
    display.value = "Error";
  }
}
```

#### 7. `hsl()` colors for theming

I used `hsl()` color values for the calculator's dark theme, which makes it easy to adjust lightness for hover and active states.

```css
button {
  background-color: hsl(0, 0%, 30%);
}
button:hover {
  background-color: hsl(0, 0%, 40%);
}
```

### Continued development

In future projects, I want to focus on:

- **TypeScript** — adding type safety to JavaScript projects
- **Keyboard support** — allowing users to type numbers and operators from the keyboard
- **Responsive design** — making the calculator look good on mobile screens
- **Avoiding `eval()`** — building a custom expression parser for better security

### Useful resources

- [MDN Web Docs - eval()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval) — Helped me understand how `eval()` works and its limitations
- [MDN Web Docs - CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) — Great reference for building the button grid
- [MDN Web Docs - Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout) — Used for centering the calculator on the page

---

## Author

- GitHub - [Ismail-SWE](https://github.com/Ismail-SWE)
