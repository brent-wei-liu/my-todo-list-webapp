# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file to-do list web application (`index.html`) with no build system, framework, or dependencies beyond Google Fonts.

## Development

Open `index.html` directly in a browser — no server or build step required:

```
open index.html
```

There are no tests, linters, or CI pipelines.

## Architecture

Everything lives in `index.html` as a self-contained single-page app:

- **CSS** (in `<style>`): Custom properties in `:root` for theming (colors, shadows, radii). Paper-grain texture via inline SVG. Responsive breakpoint at 480px.
- **HTML**: Semantic structure — header, input area with priority selector, filter bar, counter, and task list container.
- **JS** (in `<script>`): Vanilla JS, no framework. Tasks stored as an array of `{id, text, done, priority}` objects persisted to `localStorage`. Priority levels: `high`, `med`, `low` — tasks are sorted by priority on render. Filter state (`all`/`active`/`completed`) controls which tasks display.
- **Fonts**: Instrument Serif (display) + DM Sans (body) loaded from Google Fonts.
