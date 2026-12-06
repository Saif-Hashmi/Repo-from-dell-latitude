# Exercise: Create and Resolve a Merge Conflict

A conflict happens when two branches change **the same line** in different ways.

## Setup

Both partners edit the line below, on separate branches, **without talking to each other first**:

Team motto: CHANGE THIS LINE

## Steps

1. Partner A: create the branch `motto-a`, change the motto, commit, push, open a PR, and merge it.
2. Partner B: create the branch `motto-b` from the **old** `main`, change the same line differently, then push and open a PR.
3. GitHub will report: *"This branch has conflicts that must be resolved."*

## Resolving it locally (Partner B)

```bash
git checkout motto-b
git pull upstream main
```

Git marks the conflict in the file:

```
<<<<<<< HEAD
Team motto: Partner B's version
=======
Team motto: Partner A's version
>>>>>>> upstream/main
```

4. Edit the file. Keep one version or combine them, then delete the `<<<<<<<`, `=======`, and `>>>>>>>` lines.
5. Finish the merge:
   ```bash
   git add exercises/merge-conflict.md
   git commit
   git push
   ```
6. The PR now shows no conflicts and can be merged.
