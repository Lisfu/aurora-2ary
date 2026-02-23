# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file static web project — a self-contained interactive guide to secondary venture investments (`secondary-venture-guide.html`). There is no build system, package manager, or server. Open the file directly in a browser.

```bash
open index.html   # macOS
```

`index.html` er eneste fil — både kilde og Vercel-inngangspunkt. Deploy med:

```bash
vercel --prod
```

## Branding & Design

**Brand:** Aurora 2ary — a play on "secondary" with a northern lights aesthetic (purple + green).

**Target audience:** People with a basic understanding of venture investing, not experts. Language should be accessible — explain jargon when first used, prefer analogies over raw terminology.

**Color palette** (CSS custom properties on `:root`):
- Background: `#08061a` (near-black, dark purple tint)
- Accent purple: `#7c3aed` / light: `#a78bfa` / `#c4b5fd`
- Accent green: `#059669` / light: `#34d399`
- All gradients run `purple → green` (aurora direction)

**Light/dark mode:** Toggled via `data-theme="light"` on `<html>`. Light mode overrides the same custom properties in a `[data-theme="light"]` block. The toggle button is in the nav (`#theme-toggle`).

## Architecture

Everything lives in one file: HTML structure, CSS (in `<style>`), and JavaScript (in `<script>`). There are no external dependencies — no frameworks, no CDN imports.

**Layout model:** A sticky `<nav>` controls which `<section>` is visible by toggling the `.active` class. The hero block above the sections is always visible. On mobile (<640px) the nav links collapse behind a hamburger button (`toggleMenu()`).

**Aurora background:** Two CSS pseudo-elements (`.aurora-bg::before/::after`) with `blur()` and `@keyframes auroraFloat` create the animated glow effect behind all content.

**JavaScript — key functions:**
- `toggleTheme()` — switches `data-theme` attribute and updates button label
- `toggleMenu()` — opens/closes mobile nav
- `toggleCard(el)` — accordion expand/collapse for type cards in the "Typer" section
- `calcUpdate()` — reactive NAV calculator; reads four `<input>` values and writes to three result elements
- `filterGloss()` — client-side search over glossary items by toggling `.hidden`
- `renderQuestion()` / `pickAnswer()` / `nextQuestion()` / `showScore()` / `resetQuiz()` — step-by-step quiz (one question at a time); state in `currentQ`, `score`, `answered`

**Sections (by `id`):** `intro`, `types`, `prosess`, `prising`, `fordeler`, `aktorer`, `ordliste`, `quiz`
