# deka

## Cursor Cloud specific instructions

This repository is a single static HTML page (`index.html`, title "Deka"). There is no
package manager, build step, lockfile, or backend — there are no dependencies to install.

- Run (dev): serve the repo root as static files, e.g. `python3 -m http.server 8000`
  (Python 3 is preinstalled), then open `http://localhost:8000/`. `npx serve` also works.
- There is no build, lint, or test tooling configured in this repo.
- Note: `index.html` references `style.css`, which does not exist in the repo; the page
  still renders ("Welcome to Deka!" / "Hi Spencer") and the missing stylesheet 404 is expected.
