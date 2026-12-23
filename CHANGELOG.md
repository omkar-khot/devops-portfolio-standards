# Changelog

All notable changes to this repository are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Planned
- CI workflow, Dependabot, CODEOWNERS, issue and PR templates, `SECURITY.md`
- Commit-message check
- `.gitattributes` to force LF line endings
- Pinned remote hooks for ShellCheck, shfmt and yamllint

## [0.1.0] - 2026-12-23

### Added
- `LICENSE` (MIT), `.gitignore`, `.editorconfig`
- `Makefile` with `help`, `install-hooks`, `lint`, `test` and `scan` targets
- `.pre-commit-config.yaml` with pre-commit-hooks, gitleaks and local ShellCheck, shfmt and yamllint hooks
- `.yamllint.yaml`
- `docs/COMMIT-CONVENTIONS.md`, `docs/GITIGNORE-GUIDE.md` and the secret-leak lab in `docs/SECRET-LEAK-RESPONSE.md`
- `README.md` with a "Tested with" table

### Fixed (before the first release)
- Shell hooks used `types_or: [sh, bash]`, which matches no `.sh` file, so ShellCheck and shfmt were silently skipped. Now `types: [shell]`.
- `.editorconfig` sets `switch_case_indent`, so shfmt accepts indented `case` branches.
- gitleaks runs through the `gitleaks-system` hook, so no Go download or build is needed.
- Install steps run `apt update` first and install `curl`. Without the update, they failed on a new machine.

### Known issues
- The secret-leak lab is not yet run on the target OS.
