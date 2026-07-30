# recurring-prices

Published subscription price data for the **Recurring** iOS app.

This repository is the app's entire backend. There is no server and no hosted
database — the app downloads these JSON files directly from GitHub Pages.

**Do not edit these files by hand.** They are generated. Edits here are
overwritten by the next publish, and hand-edits can produce a shape the app
cannot decode, which breaks prices for every user with no error message.

## Layout

```
docs/
  markets.json          the country picker's list
  catalog/CA.json       one per market — uppercase filenames, case matters
  fx/CAD.json           exchange rates for the optional converted total
```

Served at `https://nchauhan-dev.github.io/recurring-prices/`.

## How it is updated

From the main project, which is private:

```bash
cd server
./.venv/bin/python scripts/refresh.py                    # scrape
./.venv/bin/python scripts/publish_catalog.py \
    --out ../recurring-prices --push                     # write, commit, push
```

Live within a minute. Devices pick it up on next launch, or on their daily
background refresh — roughly a day, since iOS decides when to run background
work.

## What is in here

Publicly advertised subscription prices, read from providers' own pricing pages
or typed by hand where a page cannot be read. Each plan carries:

- `source` — `live` (scraped and coherence-checked), `manual` (hand-typed,
  unverified) or `seed` (a starting value)
- `updated_at` — when that price was last confirmed

The app shows the source and date, so an unverified price never looks like a
confirmed one. **Prices drift.** Check the provider's own page before relying on
anything here.

## Privacy

Nothing personal is here and nothing personal can be. These files contain only
prices; the publishing script scans every payload for account-like fields and
refuses to write if it finds any. The app needs no account, and subscriptions
you track stay on your device.
