# cubicle

Landing page for **Cubicle**, a fictional startup — *your space to focus*.

This branch is a direct, no-gstack alternative landing page for comparison: a single minimalist static page, built as one self-contained `index.html` file with plain HTML, CSS, and a tiny progressive-enhancement script. There is no framework and no build step.

Design direction: Fraunces + Manrope, warm sand/ochre palette, centered editorial hero, CSS-only breathing focus dial, hairline feature dividers, subtle grain and glow, restrained hover, and gentle scroll reveal.

## Preview

```bash
python3 -m http.server 8000
# then visit the local server in a browser
```

You can also open `index.html` directly.

## Verification checklist

- **Loads with no build step**: open `index.html` directly or serve the folder.
- **Works with JavaScript disabled**: all content remains visible and usable because reveal styles apply only after JS adds `html.js`.
- **Reduced motion**: the reduced-motion media query disables animation and transitions.
- **Mobile-first**: layout starts as a single-column phone view and enhances to a three-column feature grid at >=720px.
- **Hover**: the CTA button lifts slightly and deepens in color.
- **Accessibility**: semantic landmarks, one `h1`, keyboard focus rings, and AA-contrast text.

### Optional HTML validation

```bash
npx --yes html-validate index.html
```
