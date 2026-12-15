# AGENTS.md

## Project overview

LeoHub is a planned student school-life platform. This repository currently contains:

- `README.md`: project description, goals, target audience, features, and links.
- `docs/index.html`: a Reveal.js project pitch served as a static GitHub Pages site.
- `mindmap.png`: the project mind map displayed in the README.

## Working with the repository

- Keep changes small and focused.
- The pitch is currently a single static HTML file; avoid introducing a build system unless it is explicitly requested.
- Do not alter project scope or rewrite product decisions without user confirmation.
- Preserve existing German/English language conventions: pitch content is mostly German, while repository documentation is currently English.
- Keep line endings and the formatting style already used by the file being edited.

## Editing the pitch

- Work primarily in `docs/index.html`.
- Reveal.js is loaded from the jsDelivr CDN. External assets and scripts should remain acceptable for GitHub Pages.
- Keep slide content readable and avoid exceeding standard Reveal.js viewport dimensions.
- Preserve the existing dark theme and accent colors unless a change is requested.
- Test presentation behavior at a reasonable browser viewport size after structural or CSS changes.

## Editing documentation

- Update `README.md` when project goals, features, links, or assets change.
- Keep relative image and internal links valid.
- Use descriptive link text and meaningful image alt text.

## Validation

- No automated build or test suite is currently configured.
- For HTML/CSS/JavaScript changes, serve the repository locally and open the pitch in a browser.
- A simple local server can be started from the repository root with:

  ```powershell
  python -m http.server 8000
  ```

  Then open `http://localhost:8000/docs/`.

- For documentation-only changes, review the rendered Markdown and verify relative links and image paths.
