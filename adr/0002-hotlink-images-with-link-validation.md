# 0002 — Hotlink images, validate links via manual workflow

**Status:** Accepted

## Context
Octocat/Mona artwork is GitHub's trademarked, copyrighted design (see octodex.github.com/faq/).
We are not allowed to copy or redistribute the images ourselves. We still want to display
them for attribution purposes.

## Decision
Hotlink every image directly from `octodex.github.com` (no images are copied into this repo).
Because hotlinked URLs can break (renamed, moved, or removed upstream), add a **manually
triggered** GitHub Actions workflow that checks every image/detail URL in
`docs/data/entries.json` and reports any that are no longer reachable. It runs on demand
(`workflow_dispatch`), not on a schedule, to keep it simple for a demo repo.

## Consequences
- No copyright/redistribution risk from storing image bytes ourselves.
- Site is dependent on octodex.github.com's uptime and URL stability.
- Requires a small link-checker script/workflow to keep the dataset accurate over time.
- If broken links are found, the UI should degrade gracefully (e.g. show a text card
  linking to the original entry instead of a broken `<img>`) — tracked as a follow-up task.
