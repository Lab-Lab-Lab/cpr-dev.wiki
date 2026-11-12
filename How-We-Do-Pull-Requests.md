**TL;DR: Nobody pushes straight to `main`. Ever.** Every change, even a one-character typo fix, goes: **issue → branch → commits → pull request → merge**.

---

## What is a pull request (PR)? 🤔

A **pull request** is how you ask the team: *"here are some changes I made on my own branch, please **pull** them into `main`."*

Instead of changing `main` directly, you:
1. make a **branch** (your own copy of the code to work on),
2. commit your changes there,
3. open a **PR** on GitHub that shows exactly what you changed (the "diff"),
4. let checks run and let someone look at it,
5. **merge** it into `main`.

The PR page becomes the permanent record of *what* changed, *why*, *who* looked at it, and *which issue* it fixed.

## How is this used in industry? 🏢

Pretty much every software company works this way. It's usually called **GitHub Flow** (or "trunk-based development" with short-lived branches). Some reasons why:

- **Code review**: a second pair of eyes catches bugs, security problems, and "wait, why did you do it this way?" before users see them. At most companies **at least one approval is required** to merge.
- **Automated checks (CI)**: tests, linters, formatters, and builds run on every PR. If they fail, the PR can't merge. Bad code gets stopped *before* it hits `main`.
- **`main` is always deployable**: in our case pushing to `main` **deploys** (see [[Source Code and Live Deployments]]). A broken push to `main` = a broken website for real teachers and students.
- **History and accountability**: six months from now, `git blame` → commit → PR → issue tells you *why* a line exists. A bare commit on `main` saying "fix" tells you nothing.
- **Teamwork without stepping on each other**: everyone works on their own branch, so people don't overwrite each other's work.
- **Easy to undo**: one PR = one logical change, so if it breaks something you can revert the whole PR in one click.

## Our workflow, step by step 🪜

### 1. Start from an issue
Every PR should be tied to an issue on the [MusicCPR Project Board](https://github.com/orgs/Lab-Lab-Lab/projects/8/views/1). If there isn't one, make one. Move the card to **In progress** when you start.

### 2. Make a branch off an up-to-date `main`
```bash
git checkout main
git pull
git checkout -b fix/rhythm-typo
```

**Branch names:** `type/short-description`

| Prefix | Use it for | Example |
|---|---|---|
| `feat/` | new feature | `feat/drop-nextauth` |
| `fix/` | bug fix | `fix/username-autocap` |
| `docs/` | docs / README / notes | `docs/pr-workflow` |
| `chore/` | cleanup, deps, config, CI | `chore/bump-node` |

### 3. Commit
Small commits with messages that say **what and why**:
```bash
git add components/teacher/grade/rte.js
git commit -m 'Fix "Rhythym" typo in RTE rating labels'
```
- ✅ `Turn off autocapitalize on the username field`
- ❌ `fix`, `stuff`, `asdf`, `changes`

**Never commit secrets** (`.env` files with real keys, passwords, tokens).

### 4. Push your branch and open the PR
```bash
git push -u origin fix/rhythm-typo
gh pr create          # or click "Compare & pull request" on GitHub
```

A good PR description has:
- **What** changed (a short summary)
- **Why** (link the issue)
- **How to test it** (what you checked, what the reviewer should click)
- **`Closes #183`**: this auto-closes the issue and moves the card to **Done** when the PR merges. For an issue in a *different* repo, write the full name: `Closes Lab-Lab-Lab/CPR-Music#183`.

Move the issue card to **In review**.

**Keep PRs small.** One issue = one PR. A 20-line PR gets reviewed today; a 2,000-line PR sits for a week.

### 5. Checks + review
- Wait for the automated checks to pass (e.g. the Black formatter check on the backend). If one fails, push more commits to the same branch and the PR updates automatically.
- Ask someone to review (Reviewers box on the right side of the PR, or ping them in Slack).
- **Reviewers**: be kind and specific. Ask questions, suggest changes, and approve when it's good. **Authors**: don't take it personally; reply to every comment.

### 6. Merge
- Use **"Squash and merge"** so each PR becomes one clean commit on `main`.
- **Delete the branch** after merging (GitHub shows a button).
- If `main` changed while you were working and there are conflicts, update your branch first:
  ```bash
  git checkout main && git pull
  git checkout fix/rhythm-typo
  git merge main        # fix any conflicts, then commit
  git push
  ```

### 7. Clean up locally
```bash
git checkout main
git pull
git branch -d fix/rhythm-typo
```

## The rules 📏

1. **No direct pushes to `main`**, and that includes admins and professors. 🙂
2. **Every PR links an issue** (`Closes #…`).
3. **Checks must pass** before merging.
4. **Don't merge your own PR without someone else looking at it** (see below for what's enforced).
5. **Backend before frontend**: if a change needs both, merge and deploy the backend PR first so the frontend never calls something that doesn't exist yet.
6. **Infra too**: changes in `cloud-architecture-dev-ops` (OpenTofu) also go through PRs, and the PR should include the `tofu plan` output.

## What GitHub enforces right now ⚙️

| Repo | Rule on `main` | Gap |
|---|---|---|
| CPR-Music | "Enforce PRs" ruleset (also on `dev`) | **Admins can bypass it**, and 0 approvals required |
| CPR-Music-Backend | "Enforce PRs" ruleset (also on `dev`) | **Admins can bypass it**, and 0 approvals required |
| cloud-architecture-dev-ops | **none** | anyone with write access can push to `main` |

**Proposed** (pending team decision):
- [ ] remove the admin bypass on the "Enforce PRs" rulesets
- [ ] require **1 approval** before merging
- [ ] require status checks to pass (backend Black check; frontend checks once Lab-Lab-Lab/CPR-Music#19 is done)
- [ ] add the same ruleset to `cloud-architecture-dev-ops`
- [ ] add a PR template (`.github/pull_request_template.md`) to each repo with What / Why / How to test / Closes

## Cheat sheet 📝
```bash
git checkout main && git pull             # start fresh
git checkout -b fix/thing                 # new branch
git add <files> && git commit -m "..."    # commit
git push -u origin fix/thing              # push branch
gh pr create                              # open PR
gh pr checks                              # see check status
gh pr merge --squash --delete-branch      # merge when approved
```

Questions? Ask in Slack or bring it up at the weekly meeting.
