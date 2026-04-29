---
applyTo: "**"
---

# Soc Ops - Social Bingo Game

A FastAPI + HTMX web application for social bingo games in in-person mixers.

## Development Checklist

- [ ] Lint: `uv run ruff check .`
- [ ] Build: `uv sync`
- [ ] Test: `uv run pytest`

## Overview

Soc Ops: Social bingo game with FastAPI backend, HTMX frontend, uv package management.

## Setup

- Python 3.13+, uv
- Commands: `uv sync`, `uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`, `uv run pytest`, `uv run ruff check .`
- Use `$BROWSER` for browser, not Simple Browser

## Architecture

- `app/main.py`: FastAPI routes/HTMX
- `app/models.py`: Pydantic models
- `app/game_logic.py`: Bingo rules
- `app/game_service.py`: Sessions
- `app/templates/`: Jinja2
- `app/static/css/app.css`: Custom utilities

Patterns: HTMX, session-based, component templates

## Conventions

Python: Pydantic, PEP 8/ruff, type hints, functional updates

Frontend: Custom CSS, no external frameworks, [design principles](.github/instructions/frontend-design.instructions.md)

General: [instructions](.github/instructions/general.instructions.md)

## Docs

- [Lab Guide](workshop/GUIDE.md)
- [README](../README.md)
- [CSS Utils](.github/instructions/css-utilities.instructions.md)

## Pitfalls

- HTMX needs full browser
- Session state resets on refresh
- Custom CSS only</content>
<parameter name="filePath">/workspaces/GitHub-Dev-workshop/.github/copilot-instructions.md