---
name: verify
description: Prove a change to the portfolio site works by running its unit tests, browser tests and a visual check. Use before saying any change to the site works and before opening a PR.
---

# Verify the portfolio

## 1. Automatic checks (what CI runs)

```bash
npm ci                             # only when node_modules is missing or outdated
npx playwright install chromium    # once
npm run verify                     # syntax and unit tests
npm run test:e2e                   # hero, performance and resilience, in a real browser
```

To use a browser that is already installed, set `CHROMIUM_PATH` to its executable.
Every line must say `ok`. Known exception (December 2026): the `intro:` checks in `perf.e2e.mjs` fail on
`main` because they look for the old intro. Report any other failure, and delete this note once they pass.

## 2. Look at it (any visible change)

```bash
node scripts/dev-server.cjs        # http://127.0.0.1:4174
```

Stop it before running the browser tests: they use the same port. Check the changed part:

- in Spanish and in English;
- in the dark and the light theme;
- at 390 and 1280 px wide, with no horizontal scroll;
- with reduced motion on, if you touched an animation.

This local server does not run `api/`. The GitHub activity block showing its fallback is correct here.

## Keep it useful

When a bug gets past this skill, add a check for it in `tests/` in the same PR as the fix.
