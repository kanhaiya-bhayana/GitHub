## ✅ Undo a rebase using `git reflog` (Recommended)

`reflog` keeps a history of where your branch **used to point**, even after rebase.

### Step 1: Check the reflog

```bash
git reflog
```

You’ll see entries like:

```
a1b2c3d HEAD@{0}: rebase finished
e4f5g6h HEAD@{1}: rebase: commit message
z9y8x7w HEAD@{5}: checkout: moving from release to feature
```

👉 Look for the commit **just before the rebase started**
Usually something like:

```
HEAD@{n}: checkout: moving from release to feature
```

---

### Step 2: Reset your branch to that commit

```bash
git reset --hard HEAD@{n}
```

Replace `n` with the correct number from reflog.

✅ This **completely undoes the rebase** and restores your branch exactly as it was.

---

## 🔁 If you already pushed the rebased branch

You must force-push to sync remote with the restored history:

```bash
git push --force-with-lease origin feature-branch
```

🔒 `--force-with-lease` is safer than `--force`.

---

## 🛑 Important warnings

* `git reset --hard` **discards local uncommitted changes**

  * If unsure, stash first:

    ```bash
    git stash
    ```
* If the branch is **shared with teammates**, tell them before force-pushing

---

## 🧠 Quick mental model

* **Rebase rewrites history**
* **Reflog remembers old history**
* **Reset moves branch pointer back**

---

## ✅ One-command summary

```bash
git reflog
git reset --hard HEAD@{before-rebase}
```
