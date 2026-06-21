# cubicle

Landing page for **Cubicle**, a fictional startup — *your space to focus*.

A single, minimalist, static landing page. Calm premium editorial styling:
warm off-white palette, Instrument Serif headline + Inter body, one muted clay
accent, hairline dividers, subtle grain and gradient glow, a CSS-built hero
visual (no images), one button hover, and a gentle scroll fade-in.

Built as one self-contained file — no framework, no build step.

## Two designs to compare

- **`index.html`** — the original: Instrument Serif + Inter, a clay accent, a
  two-column hero with a CSS "focus card" (document hairlines).
- **`alt.html`** — a substantially independent alternative for comparison:
  Fraunces + Manrope, a warm ochre/sand palette, a centered editorial hero, a
  CSS "breathing focus dial" visual, and a three-column feature grid divided by
  vertical hairlines. Same content and progressive-enhancement contract.

Open both side by side to compare directions.

## Preview

It's a static file. Any of these work:

```bash
# Just open it
open index.html

# Or serve it (recommended — keeps relative paths / fonts clean)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Verification checklist

- **Loads with no build step** — open `index.html` directly or serve the folder.
- **Works with JavaScript disabled** (critical, progressive enhancement):
  disable JS in your browser (DevTools → Command Palette → "Disable
  JavaScript", or Safari → Develop → Disable JavaScript) and reload. **All
  content stays visible and usable** — header, hero, three features, closing
  CTA, footer. The scroll-reveal only ever *hides-then-animates* under the
  `html.js` class, which is added by JS; with JS off it is never applied.
- **Reduced motion** — enable "Reduce motion" in your OS accessibility
  settings. Animations and transitions are disabled; content shows instantly.
- **Mobile-first** — resize to ~375px wide (or use device emulation). Layout is
  designed phone-first and enhances to two-column hero / three-column features
  at ≥760px.
- **Hover** — hover the "Request early access" button: it lifts slightly and
  deepens in color.
- **Scroll reveal** — with JS on, the feature points and closing CTA fade up
  gently as they enter the viewport.
- **Accessibility** — semantic landmarks (`header`/`main`/`section`/`footer`),
  a single `h1`, keyboard focus rings (`:focus-visible`), and AA-contrast text
  (button ~5.9:1, body and muted text both clear AA on the off-white
  background).

### Optional: HTML validation

```bash
npx --yes html-validate index.html
```
