# The Fork and Pull Request Workflow

```
 Friend's repo (upstream)  --fork-->  Your GitHub copy (origin)
          ^                                   |
          |  Pull Request                     | clone
          |                                   v
          +-------- push branch ------  Your computer (local)
```

## Step 1: Fork and clone

1. On GitHub, click **Fork** on your friend's repo.
2. Clone **your fork**:
   ```bash
   git clone https://github.com/<you>/Repo-from-dell-latitude.git
   ```

## Step 2: Connect to the original repo

```bash
git remote add upstream https://github.com/Saif-Hashmi/Repo-from-dell-latitude.git
git remote -v
```

- `origin` is your fork. You can push here.
- `upstream` is your friend's repo. You open PRs into it.

## Step 3: Make a branch and change something

```bash
git checkout -b docs/add-my-name
# edit files
git add .
git commit -m "Add my name to CONTRIBUTORS"
```

## Step 4: Push and open the PR

```bash
git push -u origin docs/add-my-name
```

On GitHub, open a Pull Request from `you:docs/add-my-name` into `Saif-Hashmi:main`.

## Step 5: Review and merge

- The repo owner reviews the PR, comments, and approves it or asks for changes.
- To update the PR, commit and push to the **same branch**. The PR updates by itself.
- The owner clicks **Merge pull request**.

## Step 6: Stay in sync

```bash
git checkout main
git pull upstream main
git push origin main
```

## Merge strategies on GitHub

| Option | Result |
|--------|--------|
| Create a merge commit | Keeps every commit and adds a merge commit |
| Squash and merge | Combines all PR commits into one |
| Rebase and merge | Replays the commits on top of `main` with no merge commit |
