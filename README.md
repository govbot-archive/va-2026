# Virginia legislature: 2026 Regular Session (2026)

**A finished legislative session, archived.** 2026-01-14 to 2026-03-14 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped once after the session ended (2026-11-29), when Govbot moved to one
repo per session (Nov 2026). It was `govbot-data/va-2026` until it moved here; its git history is that
scrape. Nothing here is scraped again. Corrections are made as visible
commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape it was built from | [govbot-archive/va-2026-scraper](https://github.com/govbot-archive/va-2026-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- No bill text: every bill version links to lis.virginia.gov's bill-details page, which holds no text, so there was nothing to extract. Getting the text from Virginia's own text pages is later work, as a correction.
- 399 of the 11,228 roll-call votes in OpenStates' bulk export don't match a vote here. Most likely the scraper difference seen in VA 2025 (the export comes from OpenStates' newer `bills` scraper, this repo from `csv_bills`), but they have not been reviewed one by one yet.
- 12 roll-call votes are missing: Govbot's formatter dropped each as a copy of another vote with the same bill, day, motion, chamber and counts, though each is a separately numbered roll call (as in VA 2025, where HB 1595 has Senate roll calls SV801 and SV804, both 39-0 on 2025-02-20). A fix to the formatter is in review; once it is merged they can be added as a correction.

## Layout
`country:us/state:va/sessions/2026/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first scraped it (2026-11-29 for every action here: the session was scraped once, after it ended).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
