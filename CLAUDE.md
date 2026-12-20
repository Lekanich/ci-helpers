# ci-helpers

This repository holds the shared reusable workflows for the IntelliJ plugins.
It is not a plugin.

## Git rules for this repository

- You may commit directly to `main` in this repository.
- You may push `main` to GitHub in this repository.
- Do not use a branch or a pull request.
- Use these Conventional Commits prefixes: `ci:`, `docs:`, `chore:`.
- Add a scope in parentheses to show the area. Examples: `chore(gradle)`, `chore(script)`.
- Run `actionlint` on each changed workflow before you commit.

These rules apply only to this repository.
In the other repositories, ask for approval before you push, tag, or open a pull request.

## Tags

- Ask for approval before you change a tag. Callers pin an exact tag, for example `@v1.1.0`.
- Do not move or delete a tag that a caller uses.
- Do not create a moving tag, such as `v1`.
