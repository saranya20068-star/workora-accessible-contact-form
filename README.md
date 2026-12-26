# Clear Form

An accessible contact form for **Lakeside Cycles** (a made-up bicycle shop) that validates each field in JavaScript, shows clear inline error messages connected to each control for screen readers, provides an error summary on submit, and works smoothly with the keyboard alone.

**Built for:** Workora Web Development, Task 5 (Accessible Contact Form with Validation)

**See it live:** https://saranya20068-star.github.io/workora-accessible-contact-form/

> Note: This is a practice form—nothing is actually sent anywhere.

![Clear Form showing validation summary and inline field errors](screenshot.png)

## Features

- **Four accessible fields** in page order (`name`, `email`, `subject`, `message`), each inside a `.field` container with a matching `<label for>`/`id`, `name`, `required`, helpful hints, and inline error paragraphs.
- **Subject dropdown** starting with an empty default option (`Choose one`), followed by `repair`, `booking`, `shop`, and `other`.
- **Smart client-side validation** (`validate.js`):
  - Trims leading and trailing spaces before checking.
  - Validates name length (2–80 characters), email format (`/^[^\s@]+@[^\s@.]+(\.[^\s@.]+)+$/`), allowed subject values, and message length (20–1000 characters).
  - Returns problems in page order (`checkForm`), formats singular/plural summary headings (`summaryText`), and reports remaining or extra characters (`charactersLeft`).
- **Low-friction live checking** (`main.js`):
  - Tracks edited fields with a `changed` `Set` so tabbing through untouched empty fields does not show errors.
  - Validates on `blur` only after a field has changed.
  - Rechecks immediately on `input` when a field already displays an error so messages clear as soon as the value is valid.
  - Live character counter under the message box that highlights over-limit counts in red (`data-over="true"`).
- **Accessible error summary & confirmation**:
  - Uses `novalidate` on `<form id="contact">` so custom, consistent messages replace browser pop-up bubbles.
  - Prevents default submission, validates every field, builds summary links dynamically with `document.createElement` and `textContent`, and moves focus to `#error-summary` when errors exist.
  - Moves focus to the `#sent` thank-you panel on valid submission, then resets the form, clears `changed`, and updates the counter.
- **Screen-reader & keyboard support**:
  - Connects labels, hints, error paragraphs, and the character counter via `aria-describedby`.
  - Sets `aria-invalid="true"` on invalid controls (driving both screen-reader state and the thicker red border styling).
  - Announces new blur validation errors via the `#announce` `aria-live="polite"` region.
  - Includes a skip link to `#main`, logical DOM/Tab order with no `tabindex` above `0`, and high-contrast focus rings.

## Accessibility & Testing Results

- **Automated checks (`node check.mjs`):** **23/23 passed**
- **Lighthouse Accessibility score:** **100/100** (Chrome DevTools, `http://localhost:8080/`)
- **Manual/visual checks:**
  - Verified the empty-submit error summary (`4` problems with clickable links to each field) and inline error styling (`screenshot.png`).
  - Verified the Lighthouse Accessibility audit report (`lighthouse.png`).
  - Verified `node check.mjs` output showing `23 of 23 checks passed.` (`screenshot-checks.png`).

### Lighthouse Accessibility Report (100/100)

![Lighthouse Accessibility score 100 out of 100](lighthouse.png)

### Automated Check Results (23/23 Passed)

![Output of node check.mjs showing 23 of 23 checks passed](screenshot-checks.png)

## Project Structure

- `index.html` — Page markup, skip link, error summary, contact form, thank-you panel, and `#announce` live region
- `style.css` — Layout, focus ring styles, and `aria-invalid` / `data-over` error states
- `validate.js` — Pure validation and counter helper functions (`checkName`, `checkEmail`, `checkSubject`, `checkMessage`, `checkForm`, `summaryText`, `charactersLeft`)
- `main.js` — DOM updates, live validation, screen-reader announcements, error summary links, and submit/reset handling
- `serve.mjs` — Lightweight local Node.js static server
- `check.mjs` — Provided automated check suite (unmodified)
- `favicon.svg` — Site icon
- `screenshot.png`, `lighthouse.png`, `screenshot-checks.png` — Form, Lighthouse, and check-suite screenshots

## Running It Locally

Requires **Node.js 20 or newer**. No npm packages are needed.

1. Open a terminal inside the project folder (`starter/`).
2. Start the local server:
   ```bash
   node serve.mjs
   ```
3. Open `http://localhost:8080` in your browser.
4. Run the automated checks in a second terminal:
   ```bash
   node check.mjs
   ```

## What This Project Taught Me

Building this form showed how much accessibility comes from semantic HTML (`label`, `for`/`id`, `required`, `autocomplete`, logical source order) paired with a few targeted ARIA attributes (`aria-describedby`, `aria-invalid`, and `aria-live="polite"`). Handling validation timing carefully with a `changed` `Set`, moving focus intentionally to the error summary or thank-you panel, and avoiding `innerHTML` made the form clearer and safer for both keyboard and screen-reader users.
