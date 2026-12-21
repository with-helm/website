# HELM Website

HELM's marketing website.

To Preview the website, run:
```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Edit the site in Cursor

These steps set up a new computer so someone can make AI-assisted edits in their own Cursor account.

The live site is [with-helm.com](https://with-helm.com). GitHub Pages publishes whatever lands on `main`.

### 1. Get GitHub access

The repo is public, so anyone can clone it. Pushing changes requires **Write** access on [with-helm/website](https://github.com/with-helm/website).

A repo admin can invite a GitHub account:

```bash
gh api -X PUT repos/with-helm/website/collaborators/GITHUB_USERNAME -f permission=push
```

Use your own GitHub account.

### 2. Set up the computer

1. Install [Git](https://git-scm.com/downloads). On a Mac, `xcode-select --install` is enough.
2. Install [Cursor](https://cursor.com) and sign in with your own Cursor account. A paid plan such as Pro is needed for regular Agent use.
3. Sign in to GitHub when Cursor asks, or run `gh auth login` once so clone, pull, and push work.

Cursor login unlocks Agent. GitHub login is what lets you pull and push.

### 3. Clone and open the repo

```bash
mkdir -p ~/Projects
cd ~/Projects
git clone https://github.com/with-helm/website.git
```

In Cursor: **File → Open Folder** and choose `~/Projects/website`, the folder that contains `index.html`.

You can also clone from Cursor with **Cmd+Shift+P → Git: Clone**, or **Clone Repository** from Source Control. Paste `https://github.com/with-helm/website.git`, choose a folder, then open the cloned project.

Trust the folder when Cursor asks. **Cmd+I** opens Agent.

### 4. Make an edit

This site is plain HTML and CSS. Copy and page edits do not need Node, Wrangler, or the signup worker.

1. Pull the latest `main`.
2. Ask Agent for the change in plain language. Example: "Change the homepage headline to X. Keep the existing layout, colors, and fonts. Do not rename `privacy.html` or `contact.html`."
3. Review the **Files Changed** diffs.
4. Preview with `python3 -m http.server 8000`.
5. Commit on a branch and open a pull request. Merging to `main` publishes the site.

```bash
git checkout main
git pull
git checkout -b update-homepage-copy
# make and preview the edit
git add -A
git commit -m "Update homepage copy"
git push -u origin HEAD
```

On the first commit, Git may ask for your name and email.

### Guardrails

- Keep `privacy.html` and `contact.html` at those paths. Their URLs are registered with the Apple App Store and Google Play. Edit the content freely.
- Follow `BRAND.md` for colors, type, and buttons. Agent also reads `CLAUDE.md`.
- Leave `signup-worker/` alone unless you are changing the email form.
- Work on a branch and open a pull request.
