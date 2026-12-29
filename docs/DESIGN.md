# Design principles

Cinematic but calm: the projects are the show, and the interface stays out of the way.

- **Colour:** use the variables at the top of the theme block in `style.css`, never raw hex. The dark
  theme is near-black zinc; the light one is warm cream. Every change must work in both.
- **Contrast:** text meets WCAG AA. Use `--accent-green-text` and `--accent-blue-text` for coloured
  text, because the plain accents fail on the light background.
- **Type:** IBM Plex Sans for text, Fraunces for headings. No third family.
- **Motion:** it must mean something, pause when out of view, and stop with reduced motion.
- **Pictures:** real screenshots of real projects only.
- **Speed is part of the design.** `tests/perf.e2e.mjs` limits first-load requests and layout shift.
  Do not raise a limit to make a change pass.
