# GitHub Trending — Weekly (Netlify site)

A self-contained static page: the momentum-ranked trending top 25 plus a "Marketing-relevant only" lens (curated marketing/comms top 10). Just `index.html` — no build step, no external dependencies. `netlify.toml` sets light cache + basic security headers.

Note: the "Explore with Claude" buttons use Cowork's in-app hook when available; on a public site they fall back to copying a ready-to-paste prompt to the clipboard.

---

## Option A — Netlify Drop (fastest, no setup)
1. Go to https://app.netlify.com/drop
2. Drag the whole `netlify-site` folder onto the page.
3. You get a live URL immediately (rename the site in Site settings).

To update later, drag the folder again (or use the CLI below).

## Option B — Netlify CLI (repeatable + automatable)
One-time:
```bash
npm install -g netlify-cli
cd netlify-site
netlify login          # opens browser to authorize your account
netlify deploy --prod  # first run: choose "Create & configure a new site"
```
Netlify prints a **Site ID**. After that, redeploys are one command:
```bash
netlify deploy --prod --dir=netlify-site --site=<YOUR_SITE_ID>
```
For unattended/automated deploys, use a token instead of `netlify login`:
```bash
# create a token at: Netlify > User settings > Applications > Personal access tokens
export NETLIFY_AUTH_TOKEN=<your token>   # do NOT commit this
netlify deploy --prod --dir=netlify-site --site=<YOUR_SITE_ID>
```

## Option C — Git + continuous deploy
1. Put this folder in a GitHub repo.
2. Netlify > Add new site > Import from Git > pick the repo.
3. Publish directory: the repo root (or wherever `index.html` lives). No build command.
4. Every push auto-deploys.

---

## Keeping the hosted site fresh weekly
The existing `weekly-github-trending-artifact` scheduled task already rebuilds `index.html` every Saturday. To also publish it to Netlify each week, add a deploy step to that task:

- **CLI path:** after the build, run `netlify deploy --prod --dir=<folder> --site=<SITE_ID>` with `NETLIFY_AUTH_TOKEN` set in the environment.
- **Git path:** after the build, `git commit` the new `index.html` and `git push`; Netlify auto-builds.

Tell me which method you want and I'll wire the deploy into the weekly task.
