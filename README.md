# Portfolio site

The personal site of Moataz "Moe" Elsheikh. It is one static file, `index.html`, with no build step and no tracking. The Archivo typeface loads from Google Fonts, with a system fallback.

- **Preview:** open `index.html` in a browser.
- **Publish:** push this folder's contents to the root of a repository, then choose Settings, Pages, "Deploy from a branch", `main`, `/ (root)`. `.nojekyll` tells GitHub to serve the files as they are.
- **Update the numbers:** each layer's collected test count is its `data-tests` value in `index.html`, and `data-skipped` marks tests that were skipped. Rerun the tests first, then update the note with the pass count and date. The skyline is drawn from those values. The four large figures and their date are in the Arca section.
- **Risk gate demo:** the check order and reason codes follow Arca's Python gate. The prices and dollar limits are examples.
- **Request demo:** the eight checks and their order follow `src/portal/server.py` in Arca. If those checks change, update `CHECKS` in `index.html`.
- **Look-ahead demo:** random prices made in the browser, never Arca data or results.
- **Link preview:** `og.jpg` is a picture of the first screen. The `og:` tags assume the site lives at `https://moescodez.github.io/`; change them if the address is different.
