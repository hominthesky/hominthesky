# AGENTS.md

## Cursor Cloud specific instructions

This is a **GitHub profile README repository** (`hominthesky/hominthesky`). It contains a single `README.md` with an embedded GIF that renders on the GitHub profile page.

### Repository structure

- `README.md` — the only source file; uses Markdown with an HTML comment block and an image link to a Giphy GIF.

### Development notes

- There are **no dependencies**, no build system, no tests, and no services to run.
- To preview the rendered README locally with GitHub-flavored styling, use `grip`:
  ```
  pip install grip
  grip README.md 0.0.0.0:6419
  ```
  Then open `http://localhost:6419` in a browser.
- The HTML comment block (`<!-- ... -->`) in `README.md` is intentional — it is the default GitHub profile template and is hidden when rendered.
- The external GIF URL (`https://media.giphy.com/media/Lus7XaEFQbS1y/giphy.gif`) must remain accessible for the profile to display correctly.
