# deka

## Cursor Cloud specific instructions

This repository is a single static HTML page (`index.html`). There is no build
system, package manager, dependencies, tests, or lint configuration.

### Running the app (development)

Serve the repository root as static files and open `index.html`:

```
python3 -m http.server 8000 --bind 0.0.0.0
```

Then visit `http://localhost:8000/index.html`.

### Notes

- `index.html` references `style.css`, which does not exist in the repo. The
  browser request for it 404s; this is expected and does not affect rendering.
- There are no dependencies to install, so the startup update script is a no-op.
- There is nothing to lint, test, or build.
