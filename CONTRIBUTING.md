# Contributing to PolicyVault Templates

Thank you for your interest in contributing to **PolicyVault Templates**! The guidelines below help keep the repository organised and the review process smooth for everyone.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Branch Naming Conventions](#branch-naming-conventions)
- [Submitting a Pull Request](#submitting-a-pull-request)
- [Review Process](#review-process)

---

## Code of Conduct

By participating in this project, you agree to abide by the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). Please treat all participants with respect.

---

## Getting Started

1. **Fork** the repository and **clone** your fork locally.
2. Create a new branch following the [branch naming conventions](#branch-naming-conventions) below.
3. Make your changes, then **push** the branch to your fork.
4. Open a **Pull Request** against the `main` branch of this repository.

> **Direct pushes to `main` are not allowed.** All changes must go through a pull request and pass review before being merged.

---

## Branch Naming Conventions

Branch names must follow this pattern:

```
<type>/<short-description>
```

| Type | When to use |
|------|-------------|
| `feature` or `features` | Adding a new policy template or feature |
| `hotfix` | Urgent production fixes |
| `release` | Preparing a release branch |

### Rules

- Use **lowercase letters**, **numbers**, and **hyphens** only — no spaces or underscores.
- Keep the description **short and descriptive** (3–5 words is ideal).
- Release branches may use dotted version labels like `v1.2.0`.
- Examples of valid branch names:
  - `feature/add-data-retention-policy`
  - `features/add-data-retention-policy`
  - `hotfix/urgent-policy-fix`
  - `release/v1.2.0`

---

## Submitting a Pull Request

1. Ensure your branch is up to date with `main` before opening the PR.
2. Open a pull request from your branch to `main`.
3. Fill in the pull request template (if provided) with:
   - **What** the change does.
   - **Why** the change is needed.
   - Any relevant **issue numbers** (e.g. `Closes #42`).
4. Make sure all automated checks pass before requesting a review.
   - PowerShell changes must pass the required GitHub code scanning results produced by `PSScriptAnalyzer` (from centralized `.github` workflows).
5. Request a review from at least one maintainer.

---

## Review Process

- A maintainer will review your pull request as soon as possible.
- Maintainers label pull requests `bug` for fixes or `enhancement` for new templates and enhancements so they appear in the corresponding release-note category. Labels on linked issues do not automatically label the pull request.
- You may be asked to make changes — please address all review comments.
- Once approved, a maintainer will merge the pull request.
- Merges use **squash-and-merge** to keep the commit history clean.

---

Thank you for helping improve PolicyVault Templates! 🎉
