# Contributing

Thanks for practicing with us! Please follow these steps so our history stays clean and easy to read.

## 1. Never work directly on `main`

Create a branch for each change:

```bash
git checkout main
git pull upstream main     # get the latest changes first
git checkout -b feature/short-description
```

Branch name ideas: `feature/add-cheatsheet`, `fix/typo-readme`, `docs/update-contributors`.

## 2. Write good commit messages

- Use the imperative mood: "Add login page", not "Added login page".
- Keep the first line under about 50 characters.
- One logical change per commit.

Good: `Add merge conflict exercise`
Bad: `fxgkc`, `changes`, `update`

## 3. Open a Pull Request

1. Push your branch: `git push -u origin feature/short-description`
2. On GitHub, click **Compare & pull request**.
3. Write a title and describe **what** you changed and **why**.
4. Ask your partner to review it.

## 4. Reviewing a PR

- Read the **Files changed** tab.
- Leave comments on specific lines if something is unclear.
- Choose **Approve** or **Request changes**.

## 5. After the merge

```bash
git checkout main
git pull upstream main
git branch -d feature/short-description
```
