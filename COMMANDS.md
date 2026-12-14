# Check the existing ExaminerGraph repository

The GitHub repository is [RobertMLayne/patent-examiner-analyzer](https://github.com/RobertMLayne/patent-examiner-analyzer).
Its default branch is `main`. The earlier project name in the proposal is
historical. Keep the existing repository and its history.

## Verify a checkout

From a checkout, inspect the branch, pending changes, remote URLs and recent
history. These commands leave files and branches unchanged. Keep any private
remote details out of shared logs.

```powershell
git status --short --branch
git remote get-url origin
git remote get-url --push origin
git log -1 --oneline
git ls-files -- README.md COMMANDS.md docs
```

Both URLs should identify `RobertMLayne/patent-examiner-analyzer`. Confirm
ownership before changing any remote. If there are local edits, identify who
owns them before starting a separate change.

## Review a documentation change

Check the [project overview](README.md), [original request](docs/00-project-request.md)
and [scope](docs/01-scope-and-standards.md) together. Keep implementation
claims separate from design goals. On your review branch, inspect both the
working and staged changes before opening a pull request.

```powershell
git diff --check
git diff --cached --check
git diff --cached --stat
```

These checks cover whitespace and changed paths. Open the relative links
and read the staged text before submitting it for review.
