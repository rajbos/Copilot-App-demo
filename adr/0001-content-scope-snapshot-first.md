# 0001 — Content scope: snapshot first, scrape-all later

**Status:** Accepted

## Context
The full Octodex gallery has ~160 entries. We need entry data (name, number, detail URL,
image URL, artist handles) to build the attribution index. Scraping the entire gallery
up front adds complexity (pagination/lazy-load handling, higher load on octodex.github.com,
more edge cases) before we've validated the site's design and layout.

## Decision
Start with a hand-curated **snapshot** of a subset of entries (~20–30) stored in
`docs/data/entries.json`. Treat a full automated scrape of all entries as a later,
separate enhancement — not required for v1.

## Consequences
- v1 ships faster with a small, easy-to-verify dataset.
- The data file's shape must still support the full set later without a rewrite
  (same fields, one JSON array).
- A follow-up task can add a scrape script once the site's data needs are proven out.
