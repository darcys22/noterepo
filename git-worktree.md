`git worktree` is Git’s built-in way to have **multiple working directories** (folders on disk) that all point at the **same repository**, so you can work on *two branches at once* without stashing, committing half-done work, or constantly switching branches in one folder.

### Why it’s useful for your situation

If you’ve got changes in progress (say on `feature/big-change`) and you want to quickly tackle a small bug, you can:

* keep your current working directory exactly as-is, and
* create a second folder checked out to a new “bugfix” branch.

### The mental model

* **One repo (one `.git`)**
* **Many working folders**, each attached to a branch/commit

So: same history, same remotes, different checked-out files per folder.

---

## Common workflow (copy/paste friendly)

### 1) From your main repo folder, add a new worktree

```bash
# from your existing repo
git worktree add -b bugfix/small-thing ../myrepo-bugfix origin/main
```

This:

* creates a new branch `bugfix/small-thing`
* creates a new folder `../myrepo-bugfix`
* checks it out starting from `origin/main` (change to whatever base you want)

Now you can open `../myrepo-bugfix` and fix the bug while your original folder keeps its in-progress changes.

### 2) See what worktrees exist

```bash
git worktree list
```

### 3) When you’re done, remove the extra worktree
3-a: maybe merge it back into the main repo
```
git merge bugfix/small-thing
```

then we can get rid of the worktree

```bash
# run this from the original repo folder
git worktree remove ../myrepo-bugfix
```

If you also want to delete the branch later:

```bash
git branch -d bugfix/small-thing
```

---

## A few “gotchas” to know

* **One branch can only be checked out in one worktree at a time.** (That’s a feature; it prevents you from editing the same branch in two places.)
* Worktrees share the same `.git` data, so they’re **space efficient**.
* Each worktree can have its own build artifacts, virtualenv, `node_modules`, etc. (nice for isolating).
