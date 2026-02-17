# Git Conventions
This document outlines the git conventions for commit messages, branch names, and pull requests to maintain a consistent and efficient workflow.

## Commit Messages
- Format: `<type>: Capitalized description`.
- Allowed types: `feat`, `bug`, `docs`, `style`, `refactor`, `test`, `chore`.
- Use present tense and keep it short; avoid adjectives (e.g."comprehensive", "minor" or "quick").
- Group related changes into a single commit; avoid mixing unrelated work.
- Example: `feat: Add keyboard shortcuts for navigation`.

## Branch Names
- Format: `<type>/<short-description>`.
- Allowed types: `feat`, `bug`, `docs`, `style`, `refactor`, `test`, `chore`.
- Keep lowercase, use hyphens for separators.
- Be descriptive but very concise (branch names should be as short as possible while still being clear).
- Example: `feat/add-keyboard-shortcuts`.

## Pull Requests
- Reference related issues (e.g., `Closes #123`).
- Summarize the key changes and risks in a short checklist or bullets.
- Confirm tests and linters have been run and are passing before requesting review.
- Keep PR scope focused; prefer smaller, reviewable changes.

## Workflow Checklist
1. Create a branch: `<type>/<short-description>`.
2. Make focused commits using the required prefix and present tense.
3. Run relevant tests and linters (e.g., `php artisan test`, `npm run test`, `vendor/bin/pint --dirty`).
4. Open a PR with issue references, a brief summary, and verification notes.
5. Request review only after all checks pass.

## Additional Guidelines
- Do not rewrite history on shared branches; prefer new commits over force pushes.
- Rebase your branch onto the latest `main` before opening a PR to reduce merge conflicts.
- Avoid committing generated assets unless explicitly required by the project.
- Keep commit scope narrow; extract unrelated changes into separate commits or branches.