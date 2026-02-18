# CLAUDE.md — AI Assistant Guide for xbtgbot

This file provides context, conventions, and workflows for AI assistants working in this repository.

## Project Overview

**Repository:** `ksa91seo-boop/xbtgbot`
**Description:** xbtgbot — a Bitcoin/crypto trading bot likely built around the Telegram Bot API. The project appears to be in its initial setup phase.

> **Note:** This repository is currently empty (no source files yet). This document should be updated as the codebase grows.

---

## Repository State

- No source files, dependencies, or configuration exist yet.
- The default development branch follows the pattern `claude/...` for AI-assisted work.
- Commit signing is enabled — all commits are GPG/SSH signed.

---

## Development Workflows

### Branch Naming
- AI-assisted branches: `claude/<task-id>`
- Feature branches: `feature/<short-description>`
- Bugfix branches: `fix/<short-description>`

### Commit Style
- Use imperative mood: `Add`, `Fix`, `Update`, `Remove`
- Keep subject line under 72 characters
- Include a blank line between subject and body when the body is needed
- Example:
  ```
  Add Telegram webhook handler for trade signals

  Registers the /trade command and routes incoming updates
  to the signal processing pipeline.
  ```

### Git Push
- Always push with tracking: `git push -u origin <branch-name>`
- Never force-push to `main` or `master`

---

## Conventions to Follow (Once Code Exists)

These are placeholder conventions. Update this section once the tech stack is chosen.

### Language / Runtime
- TBD — likely Node.js (TypeScript) or Python based on typical Telegram bot stacks.

### Code Style
- Enforce via a linter (ESLint for TS/JS, Ruff/Black for Python).
- Run the linter before committing.

### Testing
- Unit tests should live alongside source files or in a `tests/` directory.
- Run tests before pushing: `npm test` / `pytest` (update once stack is confirmed).

### Environment Variables
- Never commit secrets or API keys.
- Use a `.env` file locally (add to `.gitignore`).
- Document all required environment variables in `.env.example`.

### Configuration Files to Add
- `.gitignore` — exclude `node_modules/`, `.env`, `dist/`, `__pycache__/`, etc.
- `.env.example` — template for required environment variables.
- `README.md` — user-facing project documentation.

---

## Key Files to Know (Update as Project Grows)

| Path | Purpose |
|------|---------|
| _(none yet)_ | Project is not yet initialized |

---

## AI Assistant Instructions

1. **Always read files before editing them.** Do not propose changes to unseen code.
2. **Keep changes minimal and focused.** Only change what is requested or clearly necessary.
3. **Update this file** (`CLAUDE.md`) when significant architectural decisions are made, new frameworks are added, or conventions change.
4. **Do not commit secrets.** Reject any task that would add credentials to the repository.
5. **Follow the branch naming convention** — develop on `claude/<task-id>` branches and push there.
6. **Do not create unnecessary files.** Prefer editing existing files over creating new ones.
