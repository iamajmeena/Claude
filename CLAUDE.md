# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and similar tools) working in this repository.

---

## Repository Overview

**Name:** Claude
**Owner:** iamajmeena
**Status:** Early-stage / bootstrapping
**Primary branch:** `main`

This repository is currently in its initial state with minimal content. The `README.md` contains only a title placeholder. This CLAUDE.md serves as the foundational development guide and should be updated as the project evolves.

---

## Repository Structure

```
Claude/
├── README.md       # Project title placeholder (needs expansion)
└── CLAUDE.md       # This file — AI assistant guide
```

As the project grows, this section should be updated to reflect new directories and their purposes.

---

## Git Workflow

### Branch Naming Conventions

Feature branches created by AI assistants **must** follow this pattern:

```
claude/<short-description>-<session-id>
```

Examples:
- `claude/add-claude-documentation-a6Wi0`
- `claude/fix-auth-bug-Xk9pQ`

> **Critical:** Branches that do not match this pattern will fail to push with a `403` HTTP error.

### Standard Workflow

1. **Never commit directly to `main`** — always work on a feature branch.
2. Create your branch locally if it does not already exist:
   ```bash
   git checkout -b claude/<description>-<session-id>
   ```
3. Make commits with clear, descriptive messages (imperative mood, present tense):
   ```
   Add initial project structure
   Fix authentication middleware bug
   Update CLAUDE.md with new conventions
   ```
4. Push with upstream tracking:
   ```bash
   git push -u origin claude/<description>-<session-id>
   ```
5. If push fails due to **network errors** (not auth errors), retry with exponential backoff:
   - Wait 2 s → retry
   - Wait 4 s → retry
   - Wait 8 s → retry
   - Wait 16 s → retry

### Commit Message Style

- Use the imperative mood: "Add feature" not "Added feature"
- Keep the subject line ≤ 72 characters
- Separate subject from body with a blank line when additional context is needed
- Reference issue/PR numbers where relevant

---

## Development Conventions

### General Principles

- **Minimal changes:** Only modify what is directly required by the task. Do not refactor surrounding code, add unsolicited comments, or introduce new dependencies unless necessary.
- **No over-engineering:** Avoid premature abstractions, feature flags, or backwards-compatibility shims for code that isn't yet consumed elsewhere.
- **Security first:** Never introduce command injection, XSS, SQL injection, or other OWASP Top 10 vulnerabilities. Validate at system boundaries (user input, external APIs) — not in internal logic.
- **No secrets in commits:** Never commit `.env` files, credentials, API keys, or tokens.

### File Management

- Prefer editing existing files over creating new ones.
- Delete unused code rather than commenting it out or adding `// removed` notes.
- Do not create documentation files (e.g., `*.md`) unless explicitly requested.

### Code Style

No language-specific toolchain has been established yet. When it is, add linter/formatter configuration details here.

---

## AI Assistant Instructions

### What to do when the repository is minimal

When working in a near-empty repository like this one:

1. Read all existing files before proposing changes.
2. Ask clarifying questions (via `AskUserQuestion`) when the intent of a task is ambiguous.
3. Build incrementally — add structure only as it is needed.
4. Update this `CLAUDE.md` whenever significant new conventions, tools, or directories are introduced.

### Updating This File

Keep `CLAUDE.md` current as the project evolves. Specifically, update:

| Section | When to update |
|---|---|
| Repository Structure | When new top-level directories or key files are added |
| Git Workflow | When branching strategy or commit conventions change |
| Development Conventions | When linters, formatters, or style guides are adopted |
| Testing | When a test framework is introduced |
| Commands | When build/test/lint scripts are established |

---

## Commands

> No build, test, or lint commands have been configured yet. Update this section when tooling is established.

```bash
# Placeholder — fill in as the project is set up
# npm install       # install dependencies
# npm test          # run tests
# npm run lint      # run linter
# npm run build     # build project
```

---

## Testing

No test framework has been established yet. When one is added:

- Document the test runner and command here.
- Note any required environment variables or test fixtures.
- Specify whether tests must pass before pushing (`pre-push` hook).

---

## Project Context

_This section should be filled in as the project purpose becomes clear._

- **What problem does this project solve?**
- **Who are the intended users?**
- **What technologies / languages will be used?**
- **Are there any external API integrations planned?**

---

*Last updated: 2026-03-05 — Initial CLAUDE.md created for a bootstrapping repository.*
