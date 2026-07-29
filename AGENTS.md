# AGENTS.md

## Project shape
- Single static demo: one file, `index.html`, served as-is. No build step, no `package.json`, no bundler, no test runner, no linter, no CI.
- `index.html` loads Tailwind v4 via the Play CDN (no Node/build). README also lists plain CSS and JavaScript, which are still not wired up. Do not assume any toolchain exists.

## Commands
- There is nothing to install, build, or test. Skip `npm`/`pnpm`/`pip` workflows unless the user explicitly asks you to add tooling.
- To preview locally, open `index.html` in a browser, or run e.g. `python3 -m http.server` from the repo root.

## Conventions
- User-facing content is in Spanish (`<html lang="es">`). Keep UI text in Spanish unless told otherwise.
- Commit messages are Spanish (see `git log`).
- If Tailwind is requested, add it via the Play CDN `<script>` tag in `index.html` — do not introduce a Node toolchain without confirmation.
- Keep changes scoped to `index.html` unless the user asks for new files.

## Gotchas
- `README.md` contact (`juanpablo.m@outlook.com`) is a tutorial leftover and does not match the git author. Do not "fix" it to align with git config — it's not authoritative project ownership.

## Out of scope
- No tests to run, no lint to satisfy, no typecheck.
- No branch/PR/release process defined — `master` is the only branch.
