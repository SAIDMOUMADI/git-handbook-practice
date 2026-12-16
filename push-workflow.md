# Push Workflow

How to send changes from a local repository to GitHub.

## 1. Connect the local repository to GitHub

```
git remote add origin https://github.com/SAIDMOUMADI/git-handbook-practice.git
```

`origin` is a short name for the GitHub repository's URL. Check it with `git remote -v`.

## 2. Push a branch for the first time

```
git push --set-upstream origin main
```

This uploads the `main` branch and links the local branch to `origin/main`.
After that, a plain `git push` or `git pull` is enough.
For a feature branch: `git push -u origin <branch-name>` (`-u` is short for `--set-upstream`).

## 3. What a pull request is for

A pull request asks to merge a branch into `main`. It shows the changes,
lets others review and comment on them, and keeps a record of why the change was made.
Writing `closes #3` in a commit message or pull request closes issue #3 automatically when it is merged.
