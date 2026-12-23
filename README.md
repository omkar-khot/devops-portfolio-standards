# devops-portfolio-standards

> Educational example code. Not a drop-in production setup.

The baseline every repo in this DevOps portfolio starts from: ignore rules, editor settings, lint and secret-scan tooling, and commit conventions. Copy it once and every later repo inherits the same guardrails.

## What you will learn

- What belongs in `.gitignore`, and why it is a safety net and not a security control
- How pre-commit hooks catch formatting problems and leaked secrets before they enter history
- Why you **rotate a leaked key first** and rewrite history second
- How to write commit messages that tell a story

## Structure

```text
devops-portfolio-standards/
├── .editorconfig            # whitespace rules for every editor and shfmt
├── .gitignore               # secrets, state files, local clutter
├── .pre-commit-config.yaml  # hooks: yaml checks, private-key and secret scan, shell lint
├── .yamllint.yaml           # yamllint rules
├── CHANGELOG.md             # what changed per version
├── LICENSE                  # MIT
├── Makefile                 # make lint | test | scan
├── README.md
└── docs/
    ├── COMMIT-CONVENTIONS.md  # <type>(<scope>): <summary>
    ├── GITIGNORE-GUIDE.md     # what belongs in .gitignore, with a real demo
    └── SECRET-LEAK-RESPONSE.md  # break-it lab: a leaked key
```

## Tested with

The target is Ubuntu 26.04 LTS. "Authoring workspace" is a separate Linux environment used while writing the files. `make lint` and `make scan` also passed in a GitHub Codespace on Ubuntu 24.04.5 LTS, where the Ubuntu packages are older: ShellCheck 0.9.0 and shfmt 3.8.0.

| Tool | Version | Verified on | Status |
|---|---|---|---|
| Ubuntu | 26.04.1 LTS | 2026-11-03 | Reported by the author's machine |
| pre-commit | 4.7.0 | 2026-12-23 | `make lint` passed on Ubuntu 26.04.1 LTS, 2026-12-23 |
| pre-commit-hooks | v6.0.0 | 2026-12-23 | `make lint` passed on Ubuntu 26.04.1 LTS, 2026-12-23 |
| gitleaks | v8.30.1 | 2026-12-23 | Hook and `gitleaks dir` passed on Ubuntu 26.04.1 LTS, 2026-12-23 |
| ShellCheck | v0.11.0 (Ubuntu 26.04 package) | 2026-12-23 | Installed on Ubuntu 26.04.1 LTS, but this repo has no scripts to check. Passed on `.sh` files in the authoring workspace |
| shfmt | v3.12.0 (Ubuntu 26.04 package) | 2026-12-23 | Installed on Ubuntu 26.04.1 LTS, but this repo has no scripts to check. Passed on `.sh` files in the authoring workspace |
| yamllint | 1.38.0 | 2026-12-23 | `make lint` passed on Ubuntu 26.04.1 LTS, 2026-12-23 |
| GNU Make | 4.3 | 2026-11-09 | Version in the authoring workspace. The Ubuntu package also works; its version was not recorded |

## Install (Ubuntu)

These steps were run on Ubuntu 26.04.1 LTS (laptop) and Ubuntu 24.04.5 LTS (a new GitHub Codespace) on 2026-12-23. The codespace run failed until `apt update` was added. Check each tool with `--version` and update the table above if the installed version differs.

```bash
sudo apt update   # a new machine has no package list yet
sudo apt install make git curl pipx shellcheck shfmt
pipx install pre-commit==4.7.0
pipx install yamllint==1.38.0
pipx ensurepath   # puts ~/.local/bin on PATH; open a new terminal afterwards
```

**gitleaks**: do not use the Ubuntu package. It is version 8.16.0, which is too old for the `gitleaks dir` and `gitleaks git` commands used here. Install the release binary and verify its checksum:

```bash
cd "$(mktemp -d)"
V=8.30.1
BASE="https://github.com/gitleaks/gitleaks/releases/download/v${V}"
curl -fsSLO "${BASE}/gitleaks_${V}_linux_x64.tar.gz"
curl -fsSLO "${BASE}/gitleaks_${V}_checksums.txt"
# && means: install only if the checksum matches
sha256sum -c --ignore-missing "gitleaks_${V}_checksums.txt" \
  && tar xzf "gitleaks_${V}_linux_x64.tar.gz" gitleaks \
  && install -D -m 0755 gitleaks ~/.local/bin/gitleaks
```

## How to run

1. `make install-hooks` installs the git hook for this clone.
2. `make lint` runs every hook on every tracked file.
3. `make scan` scans the working tree and history for secrets.

## How to test

```bash
make lint
make test   # prints "no tests yet" until a tests/ folder exists
```

A pass is exit code 0 from both.

## Start a new repo from this baseline

1. Copy these files: `.gitignore`, `.editorconfig`, `Makefile`, `.pre-commit-config.yaml`, `.yamllint.yaml`, `LICENSE`.
2. Add a `README.md` and `CHANGELOG.md` for the new repo.
3. Run `make install-hooks` and `make lint`.
4. Commit following `docs/COMMIT-CONVENTIONS.md`.

## Design decisions

- **The repo root is the baseline**, and there is no separate `template/` folder. A copy of the files would drift from the originals. Alternative considered: a template folder or a GitHub template repository.
- **`make lint` delegates to pre-commit.** One source of truth means local and CI results cannot disagree. Alternative considered: calling each linter from the Makefile as well, which runs them twice.
- **Two secret detectors** (`detect-private-key` and gitleaks) because they use different methods. Alternative considered: gitleaks alone, which is simpler.
- **gitleaks uses the `gitleaks-system` hook**, which runs the installed binary. Alternative considered: the default hook, which pins the version but downloads Go and builds from source.
- **ShellCheck, shfmt and yamllint run as local hooks** because their pre-commit mirror tags could not be verified. Alternative considered: pinned remote hooks, which are reproducible but need confirmed tags.

## Known limitations

- The secret-leak lab has not been run on Ubuntu 26.04 yet.
- This repo has no shell scripts, so ShellCheck and shfmt report "(no files to check)" here. That is expected, but in a repo with scripts it means the hook is misconfigured.
- Local hooks use whatever tool version is installed, so versions drift between machines. Example: ShellCheck is 0.11.0 on Ubuntu 26.04 and 0.9.0 on 24.04.
- The gitleaks hook uses whatever version is installed.
- No CI yet, so nothing enforces the hooks for people who skip them.

## Roadmap

- [ ] CI workflow that runs `make lint` and the secret scan
- [ ] Dependabot, CODEOWNERS, issue and PR templates, `SECURITY.md`
- [ ] Commit-message check as a hook and in CI
- [ ] Move local hooks to pinned remote hooks once tags are confirmed

## Related repos

None yet. Later phases reuse this baseline.

## License

MIT
