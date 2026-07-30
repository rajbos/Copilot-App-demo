# 0003 — Publish `/docs` via GitHub Actions, no custom domain

**Status:** Accepted

## Context
This demo lives inside the existing `rajbos/Copilot-App-demo` repository alongside other
demos, rather than getting its own repository. We need a GitHub Pages setup that coexists
cleanly with that.

## Decision
- Site source and static assets live under `/docs` at the repo root.
- Publish with a GitHub Actions workflow (Pages "deploy from Actions" flow), not the legacy
  "deploy from branch" setting, so the build step (if any) and publish step are explicit
  and versioned.
- No custom domain — use the default `<owner>.github.io/<repo>` URL.
- The demo stays in this repository; no new repo is created for it.

## Consequences
- `/docs` is reserved for this demo's published output; other demos in this repo should
  avoid colliding with that folder.
- Using an Actions workflow (vs. branch-based Pages) makes it easy to add build steps later
  (e.g. regenerating `entries.json`) without changing the Pages source setting.
- Base path for links/assets must account for the `/repo-name/` path prefix (no custom domain).
