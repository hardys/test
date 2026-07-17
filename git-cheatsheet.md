# Git Starter Cheat Sheet (for your first pull request)

A short, no-frills guide for submitting your first PR to a repo you don't own
(like `suse-edge`). Read top to bottom — it follows the order you'll actually do things.

---

## The one workflow you need: Fork → Branch → PR

You don't have write access to the project, so you copy it, make your change on a
branch, and ask them to pull it in.

```bash
# 1. Fork the repo on GitHub (click "Fork"), then clone YOUR fork:
git clone https://github.com/YOUR-USERNAME/suse-edge.github.io.git
cd suse-edge.github.io

# 2. Make a branch for your change (never work on main):
git checkout -b fix-typo-releasenotes

# 3. Edit files, then stage and commit:
git add asciidoc/edge-book/releasenotes.adoc
git commit -m "Fix doubled word in release notes"

# 4. Push your branch to your fork:
git push origin fix-typo-releasenotes

# 5. Go to GitHub — it shows a "Compare & pull request" button. Click it,
#    write a short description, and submit.
```

That's the whole loop. Repeat step 2 onward for each new change.

📖 **Read this one:** [Creating a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)

---

## Writing a good commit message

Keep it short and describe *what the change does*, not "changes" or "update".

```
Fix doubled word in release notes
```

Rules of thumb:
- One line is fine for a small fix. Keep it under ~50 characters.
- Use the imperative: "Fix bug", not "Fixed" or "Fixes".
- No period at the end of the subject line.

📖 [Chris Beams — How to Write a Git Commit Message](https://cbeams.github.io/git-commit/)

---

## Everyday commands you'll actually use

```bash
git status          # What's changed? What's staged? (run this often)
git diff            # See exactly what you edited
git add <file>      # Stage a file for the next commit
git commit -m "..." # Save staged changes with a message
git push            # Send your commits to GitHub
git checkout -b <name>   # Create and switch to a new branch
git checkout main        # Switch back to the main branch
```

> 💡 When in doubt, run `git status`. It usually tells you what to do next.

---

## Merging vs. rebasing (just the gist for now)

You'll hear these words. For your first PRs you don't need to master them:

- **Merge** = combine two branches, keeping full history. The safe default.
- **Rebase** = replay your commits on top of the latest code, for a cleaner history.

👉 If a maintainer asks you to "rebase" or "squash your commits," that's your cue
to learn more — come back then. Don't worry about it yet.

---

## If you get stuck

- `git status` — your first debugging tool.
- Made a mess before committing? `git checkout -- <file>` restores a file to its
  last committed state.
- Ask! A messy branch is easy to fix; deleting and re-forking is always an option.

📖 Free full reference when you're ready: [Pro Git book](https://git-scm.com/book/en/v2)
