# BPM Project Rules & Workflow

## Project Identifiers
- **Repository**: `https://github.com/bgross19/BPM`
- **Google Apps Script `scriptId`**: `1kQ-N0lL7Y883BUzayVnQ52ffLsKtag24PgN-r5bA1PodLilZwA7XsdBZ`
- **Google Account**: `bgross19@gmail.com` (`personal`)
- **Database Sheet (`BPM Update`)**: `1bELSUI7xnIyqNxUPMOFTU8uRc9sGsIhkEre6LkVenmI`

## Syntax Validation
- Validate JavaScript syntax in `Code.gs` and `JavaScript.html` before pushing using WebKit's built-in JavaScriptCore:
  `/System/Library/Frameworks/JavaScriptCore.framework/Versions/Current/Helpers/jsc`

## GitHub Branch & Pull Request Workflow
- **Never push commits directly to `main`** unless explicitly instructed by the user.
- If `/Users/bgross/Projects/BPM` has a local `.git` repository initialized, use standard `git` feature branches (`git checkout -b <branch>`) + `gh pr create --base main`.
- If `/Users/bgross/Projects/BPM` does not have a local `.git` directory, deliver changes via a feature branch using `gh api` / GitHub Git Data REST API (`POST /repos/bgross19/BPM/git/refs` -> `POST /repos/bgross19/BPM/git/trees` -> `POST /repos/bgross19/BPM/git/commits` -> `PATCH /repos/bgross19/BPM/git/refs/heads/<branch>` -> `POST /repos/bgross19/BPM/pulls`).
- Always share the Pull Request URL with the user.

## Apps Script Push & Deploy
- `clasp` binary: `/Users/bgross/.local/node/bin/node /Users/bgross/.local/node/lib/node_modules/@google/clasp/build/src/index.js`
- Always pass project-local auth `-A /Users/bgross/Projects/BPM/.clasprc.json` (so BPM `bgross19@gmail.com` credentials stay isolated from global `~/.clasprc.json` and git-ignored via `.gitignore`).
- Push to `@HEAD` first for testing (`-A /Users/bgross/Projects/BPM/.clasprc.json push`); only run `-A /Users/bgross/Projects/BPM/.clasprc.json deploy -i <deploymentId> -d "<summary>"` after the user explicitly confirms changes are ready for the live Web App.

## Database Guardrail
- Never rename tabs or Row 1 column headers in the `BPM Update` Google Sheet without an explicit migration plan — the app maps every table by exact Row 1 header name.
