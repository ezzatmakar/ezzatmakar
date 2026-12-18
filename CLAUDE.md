# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

GitHub profile README repo (`ezzatmakar/ezzatmakar`). `README.md` renders on the GitHub profile page. No build, lint, or tests — content is Markdown plus inline HTML (`<div align="center">`, `<table>`, `<details>`), which GitHub sanitizes, so avoid `<style>`, `<script>`, and CSS classes.

Preview changes by pushing to `main` or with any GitHub-flavored Markdown previewer.

## Moving parts

- **Header/footer banners**: `assets/header.svg` and `assets/footer.svg` are hand-written animated SVGs (CSS keyframes + SMIL `animateMotion`), referenced from `README.md` by relative path. GitHub serves them as `<img>`, so no external fonts, scripts or links work inside them — use system font stacks. Keep text visible without animation (`animation-fill-mode: both`, negative `begin` offsets) and keep the `prefers-reduced-motion` block. Preview a still frame with `rsvg-convert -w 1200 assets/header.svg -o /tmp/header.png`; open the SVG in a browser to see motion.
- **External images**: the rest are hot-linked services (shields.io badges, skillicons.dev). skillicons returns an empty image for unknown slugs (e.g. no React Native or Expo), so use a shields.io badge for those.
- **Snake animation**: `README.md` uses a `<picture>` that switches between `github-contribution-grid-snake.svg` (light) and `-dark.svg` on the `output` branch. Both are produced by `.github/workflows/snake.yml` (`Platane/snk/svg-only@v3`) and force-pushed to `output` by `crazy-max/ghaction-github-pages`. Never edit or commit to `output` by hand.
- **Workflow**: `snake.yml` runs daily, on `workflow_dispatch`, and on every push to `main`. It pushes only to `output`, so it never re-triggers itself. Regenerate manually with `gh workflow run snake.yml`.
