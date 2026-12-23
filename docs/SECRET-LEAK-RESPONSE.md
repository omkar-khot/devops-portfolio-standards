# Break-it lab: a leaked cloud key

> Educational example. All commands below are **illustrative and were not run** in the authoring environment, because the tools they need could not be installed there. Run them yourself and note the real output.
> Angle-bracket values such as `<KEY_ID>` are deliberate placeholders in this document.

## Goal

1. Prove the pre-commit hook blocks a secret before it enters history.
2. Learn the correct response if one ever reaches a public repo: **rotate first, clean history second.**

## Part A: watch the hook block a commit

Work in a throwaway repository, never in this one. The fake key is generated at run time, so no key-shaped string is stored in this repo.

```bash
# 1. Throwaway repo with this repo's hook config
lab=$(mktemp -d) && cd "$lab"
git init -q -b main
cp <path-to>/devops-portfolio-standards/.pre-commit-config.yaml .
pre-commit install
git add .pre-commit-config.yaml && git commit -m "chore: add hook config"

# 2. Create a file holding a random, obviously fake AWS-shaped key
key="AKIA$(LC_ALL=C tr -dc 'A-Z2-7' </dev/urandom | head -c 16)"
printf '[default]\naws_access_key_id = %s\n' "$key" > demo-credentials.txt

# 3. Try to commit it
git add demo-credentials.txt
git commit -m "feat: add demo credentials"
```

**Expected (not yet observed):**
- The `gitleaks` hook reports a failure and names the rule, the file and the line.
- The commit is **not created**. `git log --oneline` still shows only the first commit.

**If the commit succeeds, that is a finding, not a failure of the lab.** Possible causes: the hook did not run (`pre-commit install` missed), gitleaks ignored the value (rules use patterns and entropy checks), or the tag pinned here behaves differently. Record which one it was.

### Diagnose it (symptom, evidence, root cause, fix)

| Step | What to do |
|---|---|
| **Symptom** | `git commit` exits non-zero and no commit appears |
| **Evidence** | The hook output: rule id, file, line (the secret itself is redacted) |
| **Root cause** | A staged line matched the AWS access key pattern |
| **Fix** | `git restore --staged demo-credentials.txt`, delete the file, and in real work load the value from the environment or a secret manager instead |

## Part B: it reached a public repo. Now what?

**Order matters. Rotate first, clean history second.**

Why: a public push can be copied by anyone, and automated scrapers watch for keys. Rewriting history afterwards does not un-copy it. Treat the key as compromised from the moment it was pushed.

1. **Rotate (stop the bleeding).** Deactivate the key, create a replacement, update whatever uses it, then delete the old one:
   ```bash
   aws iam update-access-key --access-key-id <KEY_ID> --status Inactive --user-name <USER>
   ```
2. **Assess the blast radius.** Find out whether the key was used:
   ```bash
   aws cloudtrail lookup-events \
     --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=<KEY_ID>
   ```
   Check for resources you did not create. If anything looks wrong, escalate to your security contact.
3. **Remove it from history.** Only after steps 1 and 2:
   ```bash
   git filter-repo --path <FILE> --invert-paths
   git push --force --all && git push --force --tags
   ```
   `git filter-repo` is a separate tool. Forks, clones and cached views may still hold the old commits, which is exactly why step 1 comes first.
4. **Prevent a repeat.** Keep the hook on, run `make scan` before pushing, and add a least-privilege role instead of long-lived keys where possible.

**Common mistake:** deleting the file in a new commit. The old commit still contains the key, as shown in `docs/GITIGNORE-GUIDE.md`.

## What to record after the lab

- What the hook printed, verbatim, with the secret redacted.
- Whether the commit was blocked.
- Anything that surprised you.
