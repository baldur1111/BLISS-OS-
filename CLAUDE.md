# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

Bliss OS is described as an "AI-powered deal flow and execution system" (see `README.md`). The repository is currently a skeleton: it contains only a static HTML landing page and the README. There is no build system, package manager, dependency manifest, test suite, or linter configured yet.

## Repository contents

- `iindex.html` — Static landing page (note the doubled `i` in the filename; likely intended to be `index.html`). Serving a static site, this is the file a web host would render.
- `README.md` — One-line project description.

## Running locally

There is no build step. To preview the static page, open `iindex.html` directly in a browser, or serve the directory:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000/iindex.html
```

## Conventions

- The default branch is `main`.
- When introducing tooling (package manager, build, lint, tests), update this file with the concrete commands so future sessions can build, run, and test without rediscovering them.
- If the static entry point is meant to be the site root, rename `iindex.html` to `index.html` so hosts pick it up automatically.
