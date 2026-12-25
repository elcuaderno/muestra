# Git Basics

The commands I use every day.

```bash
git status                 # what changed
git add -p                 # stage part of a file
git commit -m "Add the home page"
git pull --rebase          # bring in the remote, keep history straight
git push
```

## Undo

```bash
git restore notes.md       # drop changes to a file
git commit --amend         # fix the last commit message
git revert <commit>        # undo a commit that is already pushed
```

> [!warning]
>
> Never force-push a shared branch. Someone else's work disappears.
