# Provenance: Virginia 2026 Regular Session

This repo is the archive of one finished legislative session: **Virginia 2026 Regular Session**
(OpenStates session id `2026`, 2026-01-14 to 2026-03-14). It holds only that session's folder:

    country:us/state:va/sessions/2026/

| | |
|---|---|
| Bills | 3,646 |
| Bills with roll-call votes | 2,330 |
| Roll-call votes | 11,916 |
| Bills with extracted text | 0 |
| Checked against | OpenStates' bulk export (generated 2026-06-01): every bill is here, plus 9 the export lacks (HR 2001 to HR 2009, commending resolutions of the April 2026 reconvened session). 10,829 of the export's 11,228 roll-call votes match (see Known gaps) |
| Scraped | run [46284634926](https://github.com/govbot-archive/va-2026-scraper/actions/runs/46284634926), 2026-11-29, on a GitHub-hosted runner through Govbot's proxy: OpenStates' `va` scraper, `csv_bills` |
| Raw scrape | [`govbot-archive/va-2026-scraper`](https://github.com/govbot-archive/va-2026-scraper) @ [`2e7fc6c7`](https://github.com/govbot-archive/va-2026-scraper/tree/2e7fc6c7e37bf0d223281e801d5b9339cf6ef046) |
| Formatted | run [46284805706](https://github.com/govbot-archive/va-2026/actions/runs/46284805706), Govbot's formatter (`actions/format`) at [`c254de99`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a) |
| Moved here | 2026-12-06: this repo from `govbot-data/va-2026`, the scraper repo from `govbot-openstates-scrapers/va-2026-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#337](https://github.com/chihacknight/govbot/pull/337)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/va-2026-scraper` and `govbot-data/va-2026`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-11-29 throughout.
- The extract-text workflow then ran, but found no text it could extract (see Known gaps in README.md).
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
