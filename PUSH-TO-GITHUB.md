# Push Beluga to GitHub (working in place, inside OneDrive)

We are keeping the repo here in `06_projects/beluga/` and accepting the OneDrive corruption risk.
This sets up git **in this folder** and pushes to GitHub. Read the risk-reduction habits at the end.

Open a terminal (PowerShell or Git Bash) in this folder:
`C:\Users\Moses\OneDrive\Desktop\Claude_workspace\06_projects\beluga`

---

## Option A — if you have GitHub CLI (`gh`)

```bash
git init
git add -A
git commit -m "Beluga: design-first draft"
gh repo create beluga --public --source=. --remote=origin --push
```

Done. `gh` creates the GitHub repo and pushes in one step.

---

## Option B — manual (no `gh`)

1. On github.com, create a new **empty** repo called `beluga` (no README, .gitignore, or license).
2. Then:

```bash
git init
git add -A
git commit -m "Beluga: design-first draft"
git branch -M main
git remote add origin https://github.com/nderecash/beluga.git
git push -u origin main
```

If git asks you to sign in, the Git Credential Manager (bundled with
Git for Windows) opens a browser, log in once and it remembers.

---

## Daily iteration

```bash
git add -A
git commit -m "what changed"
git push
```

---

## Risk-reduction habits (because OneDrive may corrupt .git)

OneDrive can corrupt `.git` if it syncs while git is writing. You can't fully prevent it here, but you
can make it a non-event:

1. **Push after every work session.** GitHub then always has a clean copy you can re-clone if the
   local `.git` breaks.
2. **Pause OneDrive while doing git operations.** Click the OneDrive cloud icon in the taskbar →
   the pause icon → "Pause syncing" (2 hours). Do your commits/pushes, then let it resume. This is the
   single most effective habit.
3. **If `.git` does break** (git starts throwing "bad object" / "fatal" errors): delete the `.git`
   folder here, re-clone from GitHub into a fresh folder, and copy any uncommitted edits across. No
   work is lost as long as you pushed.

## Note
`beluga.bundle` is your offline backup of the initial state. The old `beluga - GIT SETUP.md` is
superseded by this file.
