# AGENTS.md

## Conventions

- Run Python with `uv run`, never bare `python`.
- After editing any `.py` file, run `uv run pyright` and `uvx ruff check skills`.
- Write code, comments, and docs in English. All Python must have type annotations.
- `npx skills add` copies a skill directory verbatim: docs about a skill (install, development, comparisons) live under `docs/`, never inside `skills/`. Only what the agent reads at run time belongs in a skill directory.
