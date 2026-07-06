# Setup: host the GitHub Trending page on Netlify (step by step)

Follow these in order. Anything in a grey box is a command — copy it, paste it into the Terminal
app, and press Return. You only do this whole setup once.

## The files (already in this folder)
These live together in this folder — you don't need to move or create anything:

1. **index.html** — the actual web page (the trending report visitors will see). Required.
2. **netlify.toml** — Netlify's settings (caching + basic security). Required.
3. **.gitignore** — tells Git which junk files to skip. Recommended.
4. **README.md** — plain notes for you. Optional.

This folder lives at:
`/Users/David/Documents/Work/Scribes/AI Workflow/Test/David/Website/github-trending-site`

---

## Step 1 — Open the Terminal app
Press `Cmd + Space`, type `Terminal`, press Return. A window with a text prompt opens.

## Step 2 — Go into this folder
Paste this exactly (the quotes matter because the path has spaces) and press Return:

```
cd "$HOME/Documents/Work/Scribes/AI Workflow/Test/David/Website/github-trending-site"
```

## Step 3 — Install Homebrew (only if you don't have it)
Homebrew is a tool that installs other tools. Paste this; if it says it's already installed, skip ahead:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

It may ask for your Mac password (you won't see characters as you type — that's normal) and take a few minutes.

## Step 4 — Install the GitHub tool
Paste this:

```
brew install gh
```

## Step 5 — Log in to GitHub
Paste this:

```
gh auth login
```

Answer the prompts by pressing Return on the highlighted choice:
- **GitHub.com**
- **HTTPS**
- **Yes** (authenticate Git with your GitHub credentials)
- **Login with a web browser**

It shows a one-time code — copy it, press Return, your browser opens, paste the code, click
**Authorize**. This login also lets the weekly automation push updates without asking for a password.
(If you don't have a GitHub account yet, create a free one at https://github.com/signup first.)

## Step 6 — Publish this folder to GitHub
Make sure you're still in this folder (Step 2), then paste these one at a time, pressing Return after each:

```
git init
git add -A
git commit -m "Initial site"
gh repo create github-trending-site --public --source=. --remote=origin --push
```

The last line creates the online repository and uploads your files. (If it first asks to install
"command line developer tools," click **Install** and wait, then re-run that line.)

## Step 7 — Connect Netlify to the repository
1. Go to https://app.netlify.com and log in (or sign up — free).
2. Click **Add new site** > **Import an existing project**.
3. Click **Deploy with GitHub**, authorize Netlify if asked, and pick **github-trending-site**.
4. Leave **Build command** empty. Set **Publish directory** to `.` (a single dot) if it isn't already.
5. Click **Deploy**. After a minute you get a live URL like `random-name-123.netlify.app`.
6. (Optional) Rename it: **Site configuration** > **Change site name**.

## Step 8 — Test the weekly automation
In the Claude Cowork app, open the **Scheduled** section, find
**weekly-github-trending-artifact**, and click **Run now**. It rebuilds the page, updates your
in-app view, and pushes to GitHub — Netlify then redeploys automatically. Refresh your Netlify
URL after a minute to confirm it updated.

That's it. From now on it refreshes itself every Saturday morning.

---

### If something goes wrong
- **"git: command not found" or a popup about developer tools** → click Install, wait, retry the command.
- **`gh repo create` says the name already exists** → change `github-trending-site` to another name in that command, then in Step 7 pick the new name.
- **The weekly task says it skipped the Netlify step** → the folder path wasn't found or the push failed; re-check Steps 2, 6, and that `gh auth login` succeeded.
