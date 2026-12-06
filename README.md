# Texas legislature: 89th Legislature (2025), raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of the one OpenStates scrape of this finished
session, run on 2026-12-06 after the session had ended. It is not the data most people want:
**for the bills, votes and text, use [`govbot-archive/tx-89r`](https://github.com/govbot-archive/tx-89r)**, which was formatted from this scrape.
Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/tx-89r/blob/HEAD/PROVENANCE.md) says how the
scrape was run, formatted and checked.

## What this repo is
- The scrape: run [47579575842](https://github.com/govbot-archive/tx-89r-scraper/actions/runs/47579575842), 2026-12-06, on Govbot's home runner (Ida): OpenStates' `tx` scraper, `bills votes`. Its output is commit [`15c0d1fd`](https://github.com/govbot-archive/tx-89r-scraper/tree/15c0d1fdbec82a9375a6ef3e50f6e1f4dc5deb17); nothing was scraped after it.
- It was `govbot-openstates-scrapers/tx-89r-scraper` until 2026-12-06, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/tx/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
