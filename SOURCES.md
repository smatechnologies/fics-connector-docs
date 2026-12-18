# Sources

The source repository these docs are written from, and the releases they have been checked
against. The Classic docs refresh in smatechnologies/landing-page (`automation/run-refresh.sh`)
reads this file, and the refresh (`automation/refresh-prompt.md` there) writes it. Nothing here is
published: the site mirrors `docs/`, `static/` and `sidebars.js` only.

## Source repository

- **Product:** FICS Connector
- **Repo:** https://github.com/Continuous-GHE/FICS (private)
- **Integration branch:** `develop`. Code there is not documented until a release contains it.
- **A release is** a tag matching `^[0-9]+\.[0-9]+\.[0-9]+(\.[0-9]+)?$`.
- **Clone:** the automation's own, at `~/src/classic-sources/FICS` unless `REFRESH_SOURCE`
  says otherwise. Cloned without a checkout and never written to. Never a developer's working clone.

## Release ledger

Every release listed here has been handled: documented by the refresh, or already covered by the
docs when the automation was installed. A release in the source that is **not** listed is a new
release, and the next run documents it. The refresh adds each version it documents, newest first.
**Never remove one**: the run would document that release again.

<!-- release-ledger:start -->
26.0.2
26.0.1
21.0.0
<!-- release-ledger:end -->

## Baseline (2026-12-18)

The automation was installed on 2026-12-18. The newest release in the release notes is **26.0.2**. Releases up to it are in the ledger.

**Released but not yet in the release notes.** These are left out of the ledger, so the first run
documents them, oldest first. The refresh removes each line once it is documented.

- `26.0.3` (26.0.3, 2026-12-16)

The pages were **not** re-verified against the latest release at install. A full check does
that, and runs only when someone asks for it (`run-refresh.sh --repo <name> --full`).

## Upcoming on `develop`

Rewritten by each weekly full check: doc-impacting changes on `develop` that no release
contains yet. Early warning for writers, not documentation.

*None recorded yet.*

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

*None yet.*

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

_No coverage check has run yet._

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

*None yet.*
