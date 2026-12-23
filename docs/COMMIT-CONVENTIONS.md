# Commit conventions

> Educational example. These rules are a starting point you can adapt.

Git history is documentation. A reader should be able to run `git log --oneline` and follow the story of the repo without opening a single file.

## Format

```text
<type>(<scope>): <summary>

<body: why this change was made>
```

- **type**: what kind of change it is (table below).
- **scope**: the part of the repo touched, one lowercase word, for example `lint`, `repo`, `readme`, `backup`.
- **summary**: imperative mood ("add", not "added"), no trailing period, 72 characters or fewer.
- **body**: explain **why**, not what. The diff already shows what. Wrap lines at about 72 characters. Leave a blank line between summary and body.

## Types

| Type | Use it for |
|---|---|
| `feat` | New capability, script or config |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Restructure without changing behaviour |
| `test` | Add or change tests |
| `ci` | CI pipeline changes |
| `chore` | Housekeeping: tooling, license, ignore files |

## Rules

1. **One logical step per commit.** If the summary needs "and", consider two commits.
2. **Every commit leaves the repo working.** A README must not link to files that do not exist yet, so write docs before the README that points at them.
3. **No noise commits.** No "wip", "fix stuff", "update". Fix them before pushing with `git commit --amend` (last commit only) or an interactive rebase.
4. **Never commit secrets, state files, real IPs, tokens or personal data.** The pre-commit hooks help, but the habit matters more.
5. **Tag milestones.** `v0.1.0` after the first build, `v0.2.0` after the upgrade pass, and so on. Tags make a release easy to find and compare.

## Good and bad

```text
feat(logrotate): add daily rotation config for demo app

Keeps 14 days and compresses with delaycompress so the app's current
file handle is never on a compressed file.
```

```text
fix(backup): refuse to prune when the backup directory is empty
```

Bad: `fixed stuff`, `update`, `wip`, `final final v2`.

## Trailers (optional)

Git trailers go at the end of the body, after a blank line. Example:

```text
Co-Authored-By: Name <name@example.com>
```

Use `Co-Authored-By` when someone or something else helped write the change.

## Enforcement plan

- **v1 (now):** this document, followed by habit.
- **v2:** a `commit-msg` hook and a CI check that reject messages not matching the format. The hook is a second hook type, installed with `pre-commit install --hook-type commit-msg`.

## Why bother

- A readable history makes `git bisect` and code review faster.
- Changelogs can be generated from the types.
- In an interview, a clean history shows discipline before anyone reads a line of code.
