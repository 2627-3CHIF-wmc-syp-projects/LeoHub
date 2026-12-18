# AGENTS.md

## Project purpose
- LeoHub is a planned platform to support students’ school life (organization, communication, motivation). This repo is concept/docs + pitch only—no application code.

## Technology stack
- Static content only: `README.md` (project overview), `mindmap.png` (README image), `docs/index.html` (Reveal.js 5 slide deck loaded from CDN, self-contained HTML/CSS/JS).
- No package manifest, lockfile, framework app, build system, or CI config.

## Build, test, and lint commands
- None configured. Do not invent install/build/test/lint commands.
- Preview the pitch locally by opening `docs/index.html` in a browser. Published via GitHub Pages (see README link: `https://2627-3chif-wmc-syp-projects.github.io/LeoHub/`).

## UI / content language
- `README.md`: English; keep its numbered section structure when updating.
- `docs/index.html`: German slide content. Preserve this language split unless explicitly requested.

## Security requirements
- Public static docs/site only; no backend, auth, or secret handling. Do not add credentials/tokens or private student/personal data.

## Team conventions / editing notes
- Keep `mindmap.png` filename and the `README.md` reference in sync.
- `docs/index.html`: styles are in `<style>`, slides in `<div class="slides">`, Reveal init at the file bottom. It contains two theme/style blocks (earlier teal/blue, later lime/dark override) — confirm which rule wins when changing visuals.
- Git history (on `main`, remote `2627-3CHIF-wmc-syp-projects/LeoHub`) sometimes uses commit messages like `... Closes #7`; follow that style only when the user asks for commits.
- No other agent-instruction files or `opencode.json` in the repo.
