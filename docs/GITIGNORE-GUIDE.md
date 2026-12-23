# What belongs in `.gitignore`

> Educational example. Adapt the lists to your stack.

## The one idea to remember

`.gitignore` is a **safety net**, not a **security control**. It only stops git from *noticing* files that are not tracked yet.

It does **not**:
- remove a file that was already committed,
- stop `git add -f` from adding an ignored file,
- erase anything from history.

Real protection is a secret scan before commit (see `.pre-commit-config.yaml`) plus not keeping secrets in the working tree.

## What belongs in it

| Group | Examples | Why |
|---|---|---|
| Secrets and credentials | `.env`, `*.pem`, `*.key`, `id_rsa*`, `kubeconfig`, `.vault_pass` | Leaking them is the highest-impact mistake |
| Tool state | `*.tfstate`, `.terraform/`, `.ansible/` | State files can contain secrets and cause merge conflicts |
| Generated files | `__pycache__/`, `*.pyc`, `*.retry` | Rebuilt on demand, only add noise |
| Logs and temp | `*.log`, `*.tmp`, `*.swp` | Local debris |
| Editor and OS files | `.idea/`, `.vscode/`, `.DS_Store` | Personal, not part of the project |

## What does NOT belong in it

- **`.terraform.lock.hcl`**: commit it. It pins provider versions so every run is reproducible.
- **Example files**: `.env.example` and `terraform.tfvars.example` should be committed, so newcomers see the shape without real values. The `!*.tfvars.example` rule in this repo does exactly that.
- **Source, docs, configs**: if you are tempted to ignore real project files, you probably have a layout problem.

## Gotcha: ignoring a file that is already tracked

This was run, not assumed. A file was added with `git add -f`, committed, and only then added to `.gitignore`:

```text
$ git status --short
?? .gitignore
$ git ls-files
.env
$ git check-ignore -v .env
(no output, exit code 1)
```

Git still tracks `.env`. The ignore rule changes nothing for tracked files. To stop tracking it:

```text
$ git rm --cached .env && git commit -m "chore: stop tracking .env"
$ git ls-files
(empty)
$ git show HEAD~1:.env
DEMO_VALUE=not-a-real-secret
```

Git no longer tracks the file, but **the old commit still contains it**. If that value had been a real secret, rotating it would be the only safe fix. See `docs/SECRET-LEAK-RESPONSE.md`.

## Useful commands

```bash
git check-ignore -v <path>      # which rule ignores this path (exit 1 = not ignored)
git status --ignored            # list ignored files too
git ls-files                    # what git actually tracks
git rm --cached <path>          # stop tracking, keep the file on disk
```

Real output for this repo's rules:

```text
$ git check-ignore -v .env prod.tfstate id_rsa README.md
.gitignore:26:.env	.env
.gitignore:44:*.tfstate	prod.tfstate
.gitignore:34:id_rsa*	id_rsa
```

`README.md` is not listed because no rule matches it.

## Repo-level vs global ignore

- **Repo `.gitignore`**: rules every contributor needs, committed with the project.
- **Global ignore file** (`git config --global core.excludesFile <path>`): personal rules such as your editor's folders. These stay out of the project.
