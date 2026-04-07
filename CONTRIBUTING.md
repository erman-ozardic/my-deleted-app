# Contributing Guide

## Development Workflow

1. Create a new branch from `develop`:
   ```bash
   git checkout develop
   git checkout -b feature/TICKET-123-short-description
   ```
2. Make your changes and commit
3. Open a PR targeting the `develop` branch
4. Wait for at least 1 review approval
5. Merge after CI passes

## Commit Message Format

```text
type(scope): short description

Optional longer description
```

**Types:** feat, fix, docs, style, refactor, test, chore

## Branch Naming

- `feature/TICKET-123-short-description`
- `bugfix/TICKET-456-bug-description`
- `hotfix/TICKET-789-critical-fix`
- `release/v1.2.0`
