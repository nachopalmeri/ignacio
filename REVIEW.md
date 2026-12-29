# Review guide

Report what a visitor would notice or what leaks something. Give file and line, and how it fails.

## Always check

- Text changed in one language and not in the other.
- Outside text reaching `innerHTML` without `escapeHtml`.
- An `api/` response that includes private repositories, tokens or raw upstream errors.
- Invented or exaggerated claims about experience or results.
- Broken layout on a phone, in the light theme, or with reduced motion.
- A performance limit in `tests/perf.e2e.mjs` that was relaxed.

## Keep it short

- At most five small remarks, and none about personal style.
- Skip `docs/superpowers/`, `scripts/video/` and lockfiles.
