# volleytallyapp.com — current state

Updated: 2026-12-24 by Claude Code (Opus 5.6)
Stage: **live** · Health: **idle**

VolleyTally marketing and support site.

## What is live / where main stands

- Last change 2026-09-26: privacy `#delete-data` section + home title covers Android.
- Earlier 2026-09-19: `/help/#overlay` livestream overlay section (PR #5, merge `d05a9cd`), verified live. Three dirty local files on Primary.

## In flight

- `/privacy/` Fan Zone paragraph (VolleyTally 4.1 WP-08a): merged 2026-11-27 (PR #9, effective date November 27, 2026), verified live.
- Branch `site/wp18b-watch-promo` (WP-18b, PR #10; merge is a production deploy and needs Jason's go): `config/volleytrack-promo-v1.json` (every value false), `/watch/` phase driven by `watchPage.tallyFirst` per D47 A (VolleyTrack first by default; Android Google Play fix), `/help/#volleytrack`.
- Branch `claude/journey-fixes` (local commits, not pushed, not live): `/help/` "Live match sharing" gives the steps VolleyTally 4.1.0 shows; `/live/` says so when a match code cannot be valid.

## Blockers

- None.

## Decisions for Jason

- None waiting.

## Links

- [Repo](https://github.com/HarpElle/volleytallyapp.com)
- [Live](https://volleytallyapp.com)
