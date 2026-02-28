# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

---

## Repository Overview

**Repository:** `rnewby3/claude-code`
**Purpose:** This is a Claude Code project repository. It is intended to be developed with AI-assisted workflows using Claude Code as the primary development tool.

> This repository was initialized empty. Update this section as the project's purpose, language, and architecture are established.

---

## Project Structure

```
claude-code/
├── CLAUDE.md          # This file — AI assistant guidance
└── ...                # Add structure here as the project grows
```

Update this tree as directories and key files are added.

---

## Development Workflow

### Branching Strategy

- **Main branch:** `main` (protected)
- **Feature branches:** `claude/<short-description>-<session-id>` (AI-generated work)
- **Human feature branches:** `feature/<description>` or `fix/<description>`

AI assistants **must** develop on the branch specified at session start and push only to that branch.

### Standard Git Workflow

```bash
# 1. Ensure you are on the correct branch
git checkout claude/<branch-name>

# 2. Make changes, then stage specific files (never git add -A blindly)
git add <specific-file>

# 3. Commit with a clear, imperative message
git commit -m "Add user authentication module"

# 4. Push
git push -u origin claude/<branch-name>
```

### Commit Message Conventions

Follow the [Conventional Commits](https://www.conventionalcommits.org/) style:

```
<type>(<optional scope>): <short summary>

<optional body — explain WHY, not WHAT>
```

**Types:**
| Type       | When to use                                      |
|------------|--------------------------------------------------|
| `feat`     | New feature                                      |
| `fix`      | Bug fix                                          |
| `docs`     | Documentation only                               |
| `refactor` | Code restructuring with no behavior change       |
| `test`     | Adding or updating tests                         |
| `chore`    | Build process, dependency updates, tooling       |
| `ci`       | CI/CD configuration                              |

**Examples:**
```
feat(auth): add JWT refresh token support
fix(api): handle null response from upstream service
docs: update CLAUDE.md with project structure
```

---

## Code Conventions

### General Principles

- **Simplicity first:** Write the minimum code required. Avoid premature abstractions.
- **No speculative features:** Only implement what is explicitly requested or clearly necessary.
- **No unnecessary comments:** Only comment where logic is non-obvious. Do not add docstrings to unchanged functions.
- **Security:** Validate at system boundaries (user input, external APIs). Never introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.
- **No backwards-compatibility hacks:** If code is unused, delete it completely.

### File Hygiene

- Never commit secrets, credentials, `.env` files, or API keys.
- Do not create new files unless absolutely necessary — prefer editing existing ones.
- Do not create README or documentation files unless explicitly requested.

---

## Testing

> Add testing framework details here (e.g., Jest, pytest, Go test, etc.) as the project is established.

### Running Tests

```bash
# Command TBD — update as project is set up
```

### Test Conventions

- Tests live alongside source code or in a top-level `tests/` directory (document whichever is chosen).
- All new features should have accompanying tests.
- AI assistants must not mark tasks as complete if tests are failing.

---

## Linting and Formatting

> Add linter/formatter details here (e.g., ESLint, Black, gofmt, Prettier) as tooling is established.

```bash
# Lint — command TBD
# Format — command TBD
```

---

## Environment Setup

> Document prerequisites, environment variables, and setup steps as the project is established.

```bash
# Example — replace with actual setup steps
# 1. Install dependencies
# 2. Copy .env.example to .env and fill in values
# 3. Run database migrations (if applicable)
```

---

## AI Assistant Guidelines

### What AI assistants SHOULD do

- Read files before modifying them.
- Make targeted, minimal changes scoped to the task.
- Use parallel tool calls where operations are independent.
- Confirm before taking irreversible or high-blast-radius actions (deleting files, force pushing, modifying CI/CD).
- Always push to the branch specified at session start (`claude/<name>-<session-id>`).
- Mark todos as complete immediately upon finishing each task.

### What AI assistants MUST NOT do

- Push to `main` or any branch not explicitly authorized.
- Use `git add -A` or `git add .` without verifying what is staged.
- Use `--no-verify` or `--force` without explicit user approval.
- Amend published commits.
- Add speculative features, extra error handling, or refactors beyond the requested scope.
- Introduce environment-specific code paths or feature flags unless requested.

### Risky Actions — Always Confirm First

These require explicit user confirmation before proceeding:

- Deleting files or directories
- `git reset --hard`, `git rebase`, force push
- Dropping database tables or running destructive migrations
- Modifying CI/CD pipelines or deployment configuration
- Posting to external services (GitHub issues/PRs, Slack, email)

---

## CI/CD

> Document CI/CD pipeline details here (e.g., GitHub Actions workflows) as they are created.

---

## Dependencies and Package Management

> Document the package manager and dependency update process here.

---

## Key Contacts and Resources

> Add links to relevant documentation, design docs, or team contacts here.

---

*Last updated: 2026-02-28. Update this file whenever significant structural or workflow changes are made.*
