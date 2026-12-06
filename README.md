# Repo from Dell Latitude

A practice repository for learning **Git**, **GitHub**, and the **Pull Request (PR)** workflow together.

## What's in here

| Path | Purpose |
|------|---------|
| `README.md` | This file: an overview of the repo |
| `CONTRIBUTING.md` | How to fork, branch, commit, and open a PR here |
| `CONTRIBUTORS.md` | Add your name here as your first PR |
| `docs/git-cheatsheet.md` | Everyday Git commands, with short explanations |
| `docs/pr-workflow.md` | The fork → branch → PR → merge flow, step by step |
| `exercises/` | Small practice tasks, including one that creates a merge conflict on purpose |
| `.gitignore` | Tells Git which files not to track |

## Quick start

```bash
git clone https://github.com/<your-username>/Repo-from-dell-latitude.git
cd Repo-from-dell-latitude
git checkout -b add-my-name
# edit CONTRIBUTORS.md
git add CONTRIBUTORS.md
git commit -m "Add <your-name> to contributors"
git push -u origin add-my-name
```

Then open a Pull Request on GitHub. See [docs/pr-workflow.md](docs/pr-workflow.md) for details.
