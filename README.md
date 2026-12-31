# Wonderoo — website repo

Everything for **wonderoo.win** lives in this one repository. Push a change,
and Cloudflare Pages publishes it automatically.

## What's in here

| Folder  | What it is                                   | Live at                  |
|---------|----------------------------------------------|--------------------------|
| `site/` | Lakshana's home website — reflection, work, apps | https://wonderoo.win     |
| `app/`  | Wonderoo, the kids learning app (single file)| https://play.wonderoo.win|

Each folder is a self-contained static site — plain HTML/CSS/JS, no build
step, no dependencies. The kids app saves progress in the browser
(localStorage) on each device; no accounts, no tracking.

## How publishing works

- **Push to `main` → the live site updates.** Cloudflare Pages watches this
  repo and deploys automatically, usually within about a minute. HTTPS is
  handled by Cloudflare.
- **Branches get preview links.** Push to any other branch (or open a pull
  request) and Cloudflare builds a private preview URL so changes can be
  checked before they go live. Merge to `main` when it looks right.
- `main` is production — treat it that way. Experiments go on branches first.

## Editing content from anywhere

You don't need a special setup. Any of these works, and all of them publish
the same way:

1. **Ask Rhys in Muse** — describe the change in chat; Rhys edits, commits,
   pushes, and verifies the live site.
2. **github.com web editor** — open a file in the repo, click the pencil,
   edit, and commit. Good for quick text tweaks.
3. **GitHub phone app** — same idea from your phone.
4. **Your laptop** — clone the repo, edit, commit, push with git or any editor.

## If something breaks (rollback)

Two easy ways back, no panic needed:

- **Cloudflare dashboard:** Workers & Pages → the project → Deployments →
  pick the last good deployment → **Rollback**.
- **Git:** revert the bad commit (on github.com: open the commit →
  **Revert**, or locally `git revert <commit>` and push). Cloudflare
  redeploys the reverted version automatically.

Every version stays in git history, so nothing is ever truly lost.

## Notes

- Contact email on the site is a placeholder (`hello@wonderoo.win`) — update
  it in `site/index.html` (search for the TODO comment) when ready.
- No analytics or tracking anywhere. Keep it that way unless there's a
  deliberate decision to add it.
