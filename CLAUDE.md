# CLAUDE.md — AI Assistant Guide for the Claude Repository

This file provides guidance for AI coding assistants (Claude Code and others) working in this repository. It describes the project structure, development conventions, workflows, and key rules to follow.

---

## Repository Overview

| Property     | Value                                              |
|--------------|----------------------------------------------------|
| Repo name    | Claude                                             |
| Remote       | `http://local_proxy@127.0.0.1:62051/git/iamajmeena/Claude` |
| Default branch | `main`                                           |
| Status       | Early-stage / bootstrapping                        |

This is a fresh repository. There is currently no source code, build system, or test suite. The conventions below should be applied as the project grows.

---

## Directory Structure (Expected)

As the project develops, the following layout is recommended:

```
Claude/
├── CLAUDE.md          # This file — AI assistant guidance
├── README.md          # Human-facing project overview
├── src/               # Primary source code
├── tests/             # Test files (mirrors src/ structure)
├── docs/              # Additional documentation
├── scripts/           # Utility / automation scripts
└── .github/
    └── workflows/     # CI/CD pipeline definitions
```

Update this section whenever the project structure changes significantly.

---

## Branch Strategy

| Branch pattern                    | Purpose                                |
|-----------------------------------|----------------------------------------|
| `main`                            | Stable, production-ready code          |
| `master`                          | Legacy default branch (avoid using)    |
| `claude/<description>-<session>`  | AI-generated feature / fix branches    |
| `feature/<description>`           | Human-driven feature work              |
| `fix/<description>`               | Bug fixes                              |

### Rules
- **Never push directly to `main`** — always open a pull request.
- AI assistant branches **must** follow the pattern `claude/<description>-<id>` to avoid 403 push errors.
- Delete merged branches promptly to keep the remote clean.

---

## Git Workflow

```bash
# 1. Create or switch to your working branch
git checkout -b claude/<description>-<session-id>

# 2. Make changes, stage them
git add <specific-files>          # prefer explicit files over git add -A

# 3. Commit with a descriptive message
git commit -m "feat: brief description of what changed and why"

# 4. Push with tracking
git push -u origin claude/<description>-<session-id>

# 5. Open a pull request targeting main
```

### Commit Message Convention (Conventional Commits)
```
<type>(<scope>): <short summary>

[optional body — explain the why, not the what]
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`

Examples:
```
feat(auth): add JWT-based login endpoint
fix(parser): handle empty input without throwing
docs: update CLAUDE.md with branch strategy
```

---

## Development Workflows

### Adding a New Feature
1. Identify the relevant directory under `src/`.
2. Write the implementation, keeping functions small and focused.
3. Add tests in the corresponding `tests/` path.
4. Update `README.md` if the public interface changes.
5. Commit and push on a feature branch, then open a PR.

### Fixing a Bug
1. Reproduce the bug with a failing test first, if possible.
2. Make the minimal code change to fix it.
3. Confirm the test passes and no others regress.
4. Commit with type `fix:`.

### Updating Documentation
- `README.md` — user-facing project description, setup steps, usage examples.
- `CLAUDE.md` — AI assistant guidance; keep current with structural changes.
- `docs/` — deeper technical documentation (architecture decisions, API specs).

---

## Code Conventions

These apply once a language/framework is chosen. Update this section when technology decisions are made.

### General
- Prefer clarity over cleverness.
- Keep functions/methods short and single-purpose.
- Avoid premature abstraction — three similar lines of code is better than a premature helper.
- Do not add comments that restate what the code does; comment only non-obvious *why*.
- Delete dead code rather than commenting it out.

### Security
- Never commit secrets, API keys, or credentials. Use environment variables or a secrets manager.
- Validate all input at system boundaries (user input, external APIs).
- Avoid constructing shell commands from user input (command injection risk).
- Follow OWASP Top 10 guidance when building web-facing code.

### Error Handling
- Handle errors at the boundary where they can be meaningfully acted upon.
- Do not swallow errors silently.
- Return/throw structured error types rather than raw strings where the language allows.

---

## Testing

When a test suite is established, document the commands here. Placeholder:

```bash
# Run all tests
<test-command>

# Run tests for a specific module
<test-command> <path>

# Run tests in watch mode
<test-command> --watch
```

### Testing Guidelines
- Write tests before or alongside implementation (not after).
- Prefer unit tests for pure logic; integration tests for I/O boundaries.
- Test filenames should mirror source filenames (e.g., `src/parser.ts` → `tests/parser.test.ts`).
- Keep tests independent — no shared mutable state between test cases.

---

## CI/CD

No CI pipeline exists yet. When one is added (e.g., GitHub Actions), document the workflows here and include:
- Which events trigger the pipeline (push, pull_request, etc.)
- Steps: lint → type-check → test → build
- Any required secrets/environment variables for the pipeline.

---

## Environment Variables

No environment variables are defined yet. When `.env.example` is created, list variables here:

| Variable | Required | Description |
|----------|----------|-------------|
| *(none yet)* | — | — |

Never commit `.env` files. Always commit `.env.example` with placeholder values.

---

## AI Assistant Rules

The following rules apply specifically to AI coding assistants (Claude Code, Copilot, etc.) working in this repo:

1. **Read before editing** — always read a file before modifying it.
2. **Minimal changes** — only change what is directly requested or clearly necessary.
3. **No unrequested features** — do not add functionality, refactoring, or "improvements" that weren't asked for.
4. **No secrets** — never write API keys, tokens, or passwords into source files.
5. **No force push to main** — treat main as protected.
6. **Branch naming** — AI branches must follow `claude/<description>-<session-id>`.
7. **Confirm before destructive actions** — deleting files, resetting branches, or modifying CI/CD requires explicit user approval.
8. **Keep CLAUDE.md current** — update this file whenever the project structure, tech stack, or conventions change significantly.

---

## Getting Help

- Project issues: open a GitHub issue on this repository.
- Claude Code feedback: https://github.com/anthropics/claude-code/issues
