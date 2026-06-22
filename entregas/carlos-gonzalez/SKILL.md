---
name: conventional-commits
description: ALWAYS invoke this skill before writing any git commit message, without exception — even when the commit is part of a larger task the user requested (e.g. "add these files and commit", "stage and commit"). Also invoke when the user asks to analyze pending changes, review what's ready to commit, check git status, or says things like "analyze changes", "what should I commit", "prepare a commit", or "review pending changes". Never write a commit message directly — always go through this skill first.
---

# Conventional Commits

## Current changes

!`git status --short && git diff HEAD`

## Instructions

Write, review, or improve Git commit messages using the Conventional Commits format.

## Format

Use this structure:

```text
<type>(<scope>): <description>
```

The scope is optional, but recommended when the affected area is clear.

## Commit types

Use these commit types:

- `feat`: a new feature or capability.
- `fix`: a bug fix.
- `docs`: documentation-only changes.
- `refactor`: code restructuring without behavior changes.
- `test`: adding or updating tests.
- `chore`: maintenance, configuration, dependencies, or tooling.

Examples:


## Choosing the right type

Use this logic:

- New functionality: `feat`
- Bug fix: `fix`
- Documentation only: `docs`
- Tests only: `test`
- Internal cleanup without behavior change: `refactor`
- Tooling, config, dependencies, or maintenance: `chore`

## Message rules

Commit descriptions must:

- Use imperative present tense: `add`, not `added` or `adds`.
- Explain what changed clearly.
- Be specific, not generic.
- Stay under 72 characters in the first line when possible.
- Not end with a period.
- Prefer English unless the repository uses another language.

## Examples

Good:

feat(api): add user creation endpoint
fix(auth): prevent login with inactive accounts
docs(readme): update setup instructions
refactor(core): simplify validation logic
test(api): add tests for error responses
chore(deps): update dependencies

Bad:

fix
update stuff
changes
wip
minor fixes

## Review checklist

Before returning a commit message, verify:

- It follows `<type>(<scope>): <description>`.
- The type is valid.
- The scope is useful if included.
- The description is specific.
- The verb is in imperative present tense.
- The first line is reasonably short.
- It does not end with a period.