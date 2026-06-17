# deka

## Cursor Cloud specific instructions

This repository is a single static web page (`index.html`, title "Deka"). There is no
package manager, build system, framework, lint config, or test suite — there are no
dependencies to install.

### Running the app (development)

Serve the repository root with any static file server, e.g.:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. The page shows the "Welcome to Deka" heading and a
"Hi Spencer" greeting.

### Notes

- `index.html` references `style.css`, which does not exist in the repo; the browser
  returns a harmless 404 for it and the page still renders correctly.
- There is no lint/test/build step; verification is just confirming the page renders.
