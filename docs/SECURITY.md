# Security: what we protect and what we accept

A public static site with no accounts, no database and no visitor data. Use this to judge how
serious something is.

## What matters

1. **`GITHUB_TOKEN`**: only `api/` reads it. It must never reach a response, a log or the repo.
2. **Private work**: `api/` may only expose public repositories.
3. **The page itself**: text from outside (GitHub commits, URL parameters) goes through
   `escapeHtml` before it reaches `innerHTML`, and outside links are checked first.
4. **Personal data**: only what Ignacio chose to publish.

## What we accept

- Preferences live in the visitor's `localStorage`. Nothing sensitive is stored there.
- The code is public, so nothing depends on hiding it.
- GitHub limits or failures show a fallback. That is a normal state, not an incident.

Do not add logins, trackers or cookie banners to solve a problem this site does not have.
