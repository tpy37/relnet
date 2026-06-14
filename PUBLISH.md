# Publishing RelNet to GitHub + GitHub Pages

Three short steps. Live URL once Pages is on: **https://tpy37.github.io/relnet/**

---

## Step 1 — initialize a clean git repo

Open a terminal in this `relnet` folder and run:

```bash
cd relnet
rm -rf .git          # start clean (clears any leftover repo state)
git init
git add -A
git commit -m "RelNet: in-browser relationship-network editor, analyzer & animator"
git branch -M main
```

> The `rm -rf .git` line is just housekeeping — it guarantees a fresh, clean
> repository before the first commit.

---

## Step 2 — create the GitHub repo and push

**Option A — GitHub CLI** (if `gh` is installed and you've run `gh auth login`):

```bash
gh repo create tpy37/relnet --public --source=. --remote=origin --push
```

**Option B — plain git.** First create a new **empty** repo at
https://github.com/new (owner `tpy37`, name `relnet`, public, **don't** add a
README or license). Then:

```bash
git remote add origin https://github.com/tpy37/relnet.git
git push -u origin main
```

---

## Step 3 — turn on GitHub Pages

1. Open **https://github.com/tpy37/relnet/settings/pages**
2. **Source:** Deploy from a branch
3. **Branch:** `main`  •  Folder: `/ (root)`  •  **Save**

Wait ~1 minute, then visit **https://tpy37.github.io/relnet/**.

(With the CLI you can instead run:
`gh api -X POST repos/tpy37/relnet/pages -f "source[branch]=main" -f "source[path]=/"`)

---

## Updating the site later

```bash
git add -A
git commit -m "Update RelNet"
git push
```

GitHub Pages redeploys automatically within a minute or so.

---

### Notes
- `.nojekyll` is included so Pages serves the static files without Jekyll processing.
- Everything runs client-side, so the published page needs no backend or secrets.
