# Apple Picker

A simple, dependency-free HTML form for finding out which apple types people like the most.

## Run it

Open `index.html` in any browser — that's it. No build step or server required.

## What it does

- Pick one or more favorite apple varieties (Honeycrisp, Fuji, Gala, Granny Smith, and more)
- Optionally say how you like them (fresh, pie, juice/cider, baked, salad), add your name and a comment
- Validates that at least one apple is selected
- Shows a thank-you screen with your picks
- Saves responses to the browser's `localStorage` under the key `apple-picker-responses`

## Sending responses somewhere

Right now responses stay in the browser. To collect them centrally, point the form at a backend or form service (e.g. Formspree, Google Forms, or your own endpoint) in the `submit` handler in `index.html`.

## Files

- `index.html` — the entire app (markup, styles, and script)
