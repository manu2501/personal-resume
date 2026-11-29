# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A personal resume website made of static, self-contained HTML files. There is no build step, package manager, linter, or test suite. All dependencies (Tailwind, Font Awesome, Google Fonts) load from CDNs, so previewing needs network access.

To preview, open a file directly in a browser, or serve the folder (e.g. `uv run --no-project python -m http.server`; bare `python` isn't installed on this machine) and visit `/index.html`. GitHub Pages serves `main` at https://manu2501.github.io/personal-resume/.

## Files and how they relate

- `index.html` is the main interactive resume. It uses a neo-brutalist design built on the Tailwind Play CDN (`cdn.tailwindcss.com`), with an inline `tailwind.config` that defines the `neo-*` colors, `shadow-neo*` shadows and the Space Grotesk/Space Mono fonts. Its trailing inline `<script>` adds a custom cursor, scroll-reveal animation and header parallax. Its floating "Save as PDF" button is a plain link to `alternative.html?print=1`, which opens in a new tab. The contact form sends nothing to a server; it opens the visitor's mail app with the message filled in (a `mailto:` link).
- `alternative.html` is the print/PDF version: a plain layout built on the **Tailwind v2 static CSS** from unpkg, not the Play CDN, so `tailwind.config` and v3-only utilities don't work there. When it is loaded with `?print=1`, it calls `window.print()` automatically. This is how "Save as PDF" works from `index.html`.
- `favicon.ico` is shared by all pages.

## Editing notes

- The resume content is duplicated in each HTML file. When you update details such as experience, skills or years, update both `index.html` and `alternative.html` so the web and PDF versions match.
- Each page has its own `@media print` block. Elements with `.no-print`, plus the decorative cursor and floating shapes, are hidden when printing. Check print output after layout changes.
- Content that has been retired is often left in `index.html` as HTML comments instead of being deleted. For example, the tagline and the "impact" card are commented out. Leave these comments in place unless asked to remove them.
