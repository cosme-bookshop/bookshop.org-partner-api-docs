# Bookshop.org Partner API docs

The partner API reference, published with GitHub Pages.

- `docs/openapi.yaml`: the API spec. This is the only file you normally edit.
- `docs/index.html`: renders the spec with [Scalar](https://github.com/scalar/scalar). Rarely needs changing.
- `.github/workflows/lint-openapi.yml`: checks the spec on every pull request.

## Updating the docs

1. Edit `docs/openapi.yaml` on a branch and open a pull request.
2. Wait for the "Lint OpenAPI spec" check to pass.
3. Merge. GitHub Pages republishes the site within a few minutes.

## Previewing locally

From the `docs` folder, run `python3 -m http.server 8000` and open http://localhost:8000.
(Opening `index.html` directly as a file won't work, because the browser blocks it from loading `openapi.yaml`.)
