# Architecture Decision Records

This folder tracks the key design decisions for the **Mini Mona Attribution Site** demo — a
small GitHub Pages site that credits the artists behind GitHub's Octodex ("Mona"/Octocat)
mascot artwork.

Each ADR is a short, numbered markdown file: context, decision, consequences. Add a new file
(`NNNN-title.md`) rather than editing old ones when a decision changes; mark the old one as
Superseded.

| # | Decision |
|---|----------|
| [0001](0001-content-scope-snapshot-first.md) | Content scope: snapshot first, scrape-all later |
| [0002](0002-hotlink-images-with-link-validation.md) | Hotlink images, validate links via manual workflow |
| [0003](0003-publish-docs-folder-github-actions.md) | Publish `/docs` via GitHub Actions, no custom domain |
| [0004](0004-github-style-branding.md) | GitHub-style (Primer-like) branding |
