# 0004 — GitHub-style (Primer-like) branding

**Status:** Accepted

## Context
The site catalogs GitHub's own mascot artwork, so a plain, unbranded design that leans on
GitHub's familiar look (light background, simple grid cards, GitHub-ish typography and
spacing) fits the subject matter better than a distinct custom brand. We're not building a
GitHub product, just visually nodding to it since the content is GitHub's own artwork.

## Decision
Use a GitHub-style visual language: neutral light theme, simple card grid, system/GitHub-like
font stack, minimal custom color palette. No need to pull in the actual Primer CSS framework
for a "mini" static site — approximate the look with plain CSS to keep the site dependency-free.

## Consequences
- Fast to build and keeps the site framework-free (no build step required for styling).
- Should not use GitHub's logo/Octocat marks as our own site's branding/favicon (would step
  back into the trademark issue this project already avoids elsewhere).
- Visual polish is a "nice to have" pass, not a blocker for shipping v1.
