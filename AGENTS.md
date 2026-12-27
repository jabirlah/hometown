# AGENTS.md — Guardrails

Rules for every agent or automation that works with this repository and the
GitHub account that owns it. The goal is simple: keep the account in good
standing with GitHub. Never risk a suspension or a rate-limit ban.

## Hard rules

1. **Never violate the GitHub Terms of Service or Acceptable Use Policies.**
   Read them if unsure. Examples of things that are not allowed:
   - Spam, scraping, excessive automated activity, fake engagement.
   - Trying to get around rate limits, bans, or access controls.
   - Creating many accounts or repos to dodge limits.
   - Uploading malware, secrets, private data, or content you have no right to.
   - Using the API for things GitHub does not allow (e.g. auto-following,
     mass starring, mass opening issues or PRs).

2. **Do not bulk commit.**
   - Make small, focused commits. One change per commit.
   - Do not push loops of empty or tiny commits. Do not force-push to rewrite
     history on shared branches.
   - Do not commit generated files, large binaries, `node_modules`, build
     output, or secrets.

3. **Do not call the GitHub API too many times.**
   - Keep API calls low and deliberate. Every call should have a clear reason.
   - Do not poll in a loop. Do not retry rapidly on errors. Back off when you
     see a rate-limit response (HTTP 403/429).
   - Do not write scripts that call the API in a tight loop or at scale.
   - Check the rate limit before big tasks and stop before you hit the limit.
   - Prefer one batched call over many small calls when the API supports it.

4. **Do not do anything that could get the GitHub account suspended.**
   - No abuse, no automation that looks like abuse, no attempts to bypass
     protections, no scraping of GitHub pages or the API.
   - No actions that touch other users' repos, issues, or accounts without
     their explicit permission.
   - Do not push code that violates the law or GitHub policy.
   - Do not share or leak access tokens. Keep secrets out of the repo.

5. **Stay in scope.**
   - Only work in this repository and on branches for this task.
   - Do not change repo settings, visibility, or access without the owner's
     request.
   - When in doubt, stop and ask the owner instead of guessing.

## Quick checklist before you push

- [ ] Small, meaningful commit(s).
- [ ] No secrets or large files.
- [ ] No API loops or retries that could hammer GitHub.
- [ ] Nothing that breaks GitHub's Terms of Service or Acceptable Use.
- [ ] You would be comfortable if the repo owner's account were audited.

## Working language

Always reply to the repo owner in Arabic. The owner writes in Arabic and
expects every reply in Arabic, including status and questions.
