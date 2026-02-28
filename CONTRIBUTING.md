# Contributing Guide

Thanks for contributing.

## Workflow

1. Create a branch from `main`.
2. Keep commits focused and use Conventional Commits.
3. Run lint, tests, and build before opening a PR.
4. Open a PR using the template and include evidence (logs/screenshots if relevant).

## Branch Naming

Use one of these patterns:

- `feat/<short-description>`
- `fix/<short-description>`
- `chore/<short-description>`
- `docs/<short-description>`

## Commit Style

Examples:

- `feat(api): add email validation endpoint`
- `fix(ci): pin node version for deterministic builds`
- `docs(readme): clarify local setup steps`

## Minimum Quality Gate

Before PR:

- Lint passes
- Tests pass
- Build passes (if repository has build step)
- No secrets committed (`.env`, keys, tokens)

## Pull Requests

PRs should include:

- Clear summary of what changed and why
- Risks and rollback plan if applicable
- Validation steps and outputs

## Security

For vulnerabilities, do not open a public issue.
Follow `SECURITY.md`.
