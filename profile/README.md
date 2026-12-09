# Conventional Branch

[![Conventional Branch](https://conventionalbranch.org/badge.svg)](https://conventionalbranch.org/)
[![Website](https://img.shields.io/static/v1?label=Website&message=conventionalbranch.org&color=6192c3)](https://conventionalbranch.org/)

**Conventional Branch** is a specification for Git branch names. It defines a small
convention, `<type>/<description>`, in which every branch declares its own purpose —
turning a branch name into something your CI/CD pipelines, review policies, and tooling
can act on directly.

```text
feature/add-login-page
bugfix/fix-header-bug
hotfix/security-patch
release/v1.2.0
chore/update-dependencies
```

The specification is published in [machine-readable form](https://conventionalbranch.org/spec.json),
with a [JSON Schema](https://conventionalbranch.org/schema/v1/spec.schema.json), permanent
version-pinned endpoints, and language-agnostic conformance fixtures, so supporting it is a
solved problem for any tool.

[Read the specification](https://conventionalbranch.org/) ·
[Enforce it](https://conventionalbranch.org/enforce/) ·
[Adopters](https://conventionalbranch.org/about/#projects-using-conventional-branch) ·
[Contribute](https://github.com/conventional-branch/conventional-branch/blob/main/CONTRIBUTING.md)

## Read it in your language

[English](https://conventionalbranch.org/) ·
[简体中文](https://conventionalbranch.org/zh/) ·
[繁體中文](https://conventionalbranch.org/zh-hant/) ·
[日本語](https://conventionalbranch.org/ja/) ·
[Deutsch](https://conventionalbranch.org/de/) ·
[Español](https://conventionalbranch.org/es/) ·
[Français](https://conventionalbranch.org/fr/) ·
[Polski](https://conventionalbranch.org/pl/) ·
[Português (Brasil)](https://conventionalbranch.org/pt-br/) ·
[Русский](https://conventionalbranch.org/ru/) ·
[ภาษาไทย](https://conventionalbranch.org/th/)

## Teach your coding agent

Install the [Conventional Branch Skill](https://github.com/conventional-branch/conventional-branch/blob/main/skills/conventional-branch/SKILL.md)
so Claude Code, Cursor and other AI coding assistants create and validate branch names that
follow the specification:

```bash
npx skills add conventional-branch/conventional-branch --skill conventional-branch
```

## Enforce it

Validation lives in [commit-check](https://github.com/commit-check/commit-check), a pre-commit
hook and CLI that checks branch names against the specification's type prefixes by default, and
in [commit-check-action](https://github.com/commit-check/commit-check-action), the same check on
every pull request:

```yaml
- uses: commit-check/commit-check-action@v2
  with:
    branch: true
    message: false  # true also checks commit messages against Conventional Commits
```

GitHub rulesets, GitLab push rules, Bitbucket Pipelines and a dependency-free Git hook — each
carrying the regex from the published spec — are at [conventionalbranch.org/enforce](https://conventionalbranch.org/enforce/).
