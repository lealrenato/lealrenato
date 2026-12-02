# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A GitHub profile README repository (`lealrenato/lealrenato`), not an application. There is no source code, build, lint, or test tooling — only content and one workflow. The README is written in Portuguese ("Ola! Eu sou Renato Leal, Desenvolvedor").

## Structure

- `README.md` — the profile page rendered on github.com/lealrenato. It is HTML-heavy markdown: centered `<div>`s, devicon tech-stack icons (JS, HTML, CSS, Python, C, C#, Go), contact badges (shields.io), and external stats cards from `github-readme-stats.vercel.app`.
- `.github/workflows/cobrinha.yml` — scheduled workflow ("Generate Datas") that generates the contribution-grid snake animation.

## How the snake animation works

The workflow uses `Platane/snk/svg-only` to render `dist/github-contribution-grid-snake.svg` for user `lealrenato`, then `crazy-max/ghaction-github-pages` pushes `dist/` to the **`output` branch**. The README embeds the SVG via `raw.githubusercontent.com/lealrenato/lealrenato/output/github-contribution-grid-snake.svg` (must be the raw URL; a `github.com/.../blob/...` URL returns an HTML page and the image won't render), so:

- Renaming the SVG path in the workflow requires updating the image URL in `README.md` (and vice versa).
- The `output` branch is generated; don't edit it by hand. It only exists after the workflow has run successfully once (trigger it via `workflow_dispatch`).
- The workflow needs `permissions: contents: write` to push the branch, and runs on `workflow_dispatch` plus cron `0 */12 * * *`.

## Notes

- This directory is not currently a git repository, and the directory name (`lealrenato-main`) differs from the GitHub repo name the README URLs refer to (`lealrenato/lealrenato`).
- Previewing changes means viewing the rendered README on GitHub; external images (stats cards, badges) won't render offline.
