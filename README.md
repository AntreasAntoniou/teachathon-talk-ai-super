# AI Superpowers Talk

## Overview

This repository contains the working materials for the **AI Superpowers** talk — a 10-minute session that distills how research intuition paired with deliberate AI tooling produced a competitive Lerobot hackathon entry in only 90 minutes of focused work.

- **Slides:** `slides/slides.md`
- **Outline Guardrail:** `tests/test_outline.py`
- **Supporting Outline:** `slides/outline.md`

## Structure

- `slides/` — Markdown source for slides and outline
- `tests/` — pytest-based checks ensuring narrative anchors stay intact
- `docs/` — space for handouts, QR collateral, and alternative framings
- `scripts/` — The context engineering toolkit (`map_directory.py`, `ingest_content.py`).
- `.cursorrules` — A powerful, ready-to-use persona for your AI assistant that implements the workflow described in this talk.

## Usage

1. Update `slides/slides.md` as the canonical deck content.
2. Run `python -m pytest 15_codebases/ai_superpowers_talk/tests` to ensure required sections remain present.
3. When ready for presentation, convert the Markdown deck using your preferred workflow (e.g., Marp, reveal.js, Deckset).

## References Reused

Content draws from the `AI-assisted-development` repository (private), specifically modules on prompt engineering, `.cursorrules` design, and AI-assisted workflow phases.


