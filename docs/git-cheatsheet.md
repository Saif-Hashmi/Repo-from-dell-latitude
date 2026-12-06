# Git Cheatsheet

## Setup (once per machine)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Starting out

| Command | What it does |
|---------|--------------|
| `git clone <url>` | Copy a remote repo to your computer |
| `git init` | Turn the current folder into a new repo |
| `git status` | Show changed, staged, and untracked files |

## Saving changes

| Command | What it does |
|---------|--------------|
| `git add <file>` | Stage one file for the next commit |
| `git add .` | Stage every change in the current folder |
| `git commit -m "message"` | Save the staged changes as a commit |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |

## Branches

| Command | What it does |
|---------|--------------|
| `git branch` | List local branches |
| `git checkout -b <name>` | Create a branch and switch to it |
| `git switch <name>` | Switch to an existing branch |
| `git merge <name>` | Merge `<name>` into the current branch |
| `git branch -d <name>` | Delete a merged branch |

## Working with GitHub

| Command | What it does |
|---------|--------------|
| `git remote -v` | Show the remotes (`origin`, `upstream`) |
| `git remote add upstream <url>` | Link to the original repo you forked from |
| `git fetch upstream` | Download changes without merging them |
| `git pull` | Fetch and merge from the tracked branch |
| `git push -u origin <branch>` | Upload a branch and set it to track the remote |

## History

| Command | What it does |
|---------|--------------|
| `git log --oneline --graph --all` | Compact visual history |
| `git show <commit>` | Show what one commit changed |
| `git blame <file>` | Show who last changed each line |

## Undoing things

| Command | What it does |
|---------|--------------|
| `git restore <file>` | Throw away unstaged changes to a file |
| `git restore --staged <file>` | Unstage a file but keep the changes |
| `git commit --amend` | Fix the last commit (only before pushing) |
| `git revert <commit>` | Make a new commit that undoes an old one (safe after pushing) |
