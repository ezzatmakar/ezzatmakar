# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

GitHub profile README repo (`ezzatmakar/ezzatmakar`). `README.md` renders on the GitHub profile page. No build, lint, or tests — content is Markdown plus inline HTML (`<div align="center">`, `<table>`, `<details>`), which GitHub sanitizes, so avoid `<style>`, `<script>`, and CSS classes.

Preview changes by pushing to `main` or with any GitHub-flavored Markdown previewer.

## Moving parts

- **Header/footer banners**: `assets/header.svg` and `assets/footer.svg` are hand-written animated SVGs (CSS keyframes + SMIL `animateMotion`), referenced from `README.md` by relative path. GitHub serves them as `<img>`, so no external fonts, scripts or links work inside them — use system font stacks. Keep text visible without animation (`animation-fill-mode: both`, negative `begin` offsets) and keep the `prefers-reduced-motion` block. Preview a still frame with `rsvg-convert -w 1200 assets/header.svg -o /tmp/header.png`; open the SVG in a browser to see motion.
- **External images**: the rest are hot-linked services (shields.io badges, skillicons.dev). skillicons returns an empty image for unknown slugs (e.g. no React Native or Expo), so use a shields.io badge for those.
- **Snake animation**: `README.md` embeds `https://raw.githubusercontent.com/ezzatmakar/ezzatmakar/output/github-contribution-grid-snake-dark.svg`. That file is produced by GitHub Actions (`Platane/snk/svg-only@v3`) and force-pushed to the `output` branch by `crazy-max/ghaction-github-pages`. Never edit or commit to `output` by hand.
- **Workflows**: `.github/workflows/main.yml` and `snake.yml` are near-duplicates (both named "generate animation", both write `dist/` to `output`; they differ only in cron and `ghaction-github-pages` version v3.1.0 vs v4). Both run on a daily schedule and `workflow_dispatch`. Their `push` trigger targets `master`, but the default branch is `main`, so pushes do not trigger them — run manually via `gh workflow run snake.yml` if the SVG needs regenerating.
