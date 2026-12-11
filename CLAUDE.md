# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository state

Tiny scratch repo (not a git repository) with no build system, package manager, linter, or tests. There is nothing to install or compile.

- `formulario.html` — the only real code: a self-contained, single-file contact form (HTML + inline CSS + inline JS, UI text in Spanish). Run it by opening the file directly in a browser.
- `pruebasuma.txt` — a one-line note (`2 + 2 = 4`); not part of any program.

## Architecture of `formulario.html`

- Three fields: `primerNombre` (required), `segundoNombre` (optional), `telefono` (required).
- Validation is done only by native HTML5 attributes (`required`, `pattern="[0-9]{7,10}"`, `inputmode="numeric"`); the script adds no custom validation. If the phone rule changes, update both the `pattern` and the `title`/`<small>` hint text, which repeat it.
- The submit handler calls `preventDefault()` and renders the data into `#resultado` — nothing is sent to a server. The reset handler hides `#resultado`.
- No external dependencies, so keep it a single file unless asked otherwise.
