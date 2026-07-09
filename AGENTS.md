# AGENTS.md

## Architecture
This is a static, single-file site: `index.html` at the project root contains all markup, CSS, and JS inline. There is no build step, bundler, or framework — Netlify serves the file directly.

## Key files
- `index.html` — the entire site (interactive industry/enterprise distribution chart).

## Conventions
- Keep it a static, dependency-free HTML file unless the user asks to introduce a framework or build pipeline.
- Preserve the existing visual theme (paper/ink/indigo/seal color palette, Noto Serif SC / Noto Sans SC / JetBrains Mono fonts) when making edits.
