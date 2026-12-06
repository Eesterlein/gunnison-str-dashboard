# Gunnison STR Monitor (public demo)

A free, self-updating (monthly) dashboard of short-term rental listings (stays of 30 days or less) in **unincorporated Gunnison County, Colorado**. Each listing is matched to a county assessor account and parcel.

**Live demo:** https://eesterlein.github.io/gunnison-str-dashboard/

This is the public demo: Airbnb listings plus public county parcel data, no vendor or staff data. An independent project, not an official Gunnison County system. Parcel matches come from Airbnb map pins, which Airbnb deliberately offsets, so a Low or Medium match can name the wrong owner. Treat matches as leads to verify.

**Hosted edition.** This repo's monthly scan also feeds a hosted app (private repo `gunnison-str-app`, on DigitalOcean) with real accounts and private team workspaces. A team can upload its own Host Compliance export, confirm parcels, load a license list and download mail-merge letters, and only that team sees its data.

## What it does

On the 15th of each month a GitHub Action:

1. Searches Airbnb's public map results across ~300 map tiles. The tiles cover every improved parcel outside the five incorporated towns (Gunnison, Crested Butte, Mt. Crested Butte, Marble, Pitkin). Each tile is searched in 4 date windows, so listings booked on some dates still show up.
2. Keeps only houses, condos and guesthouses. Hotels, campsites, RV sites, tents and glamping are excluded, as are listings inside the towns.
3. Matches each listing pin to the nearest improved parcel in the county GIS and rates the match:
   - **High:** only one improved parcel within 300 ft, and the pin is within 150 ft of it
   - **Medium:** 2–3 parcels within 300 ft
   - **Low:** a dense area (condos, townhomes); the dashboard lists up to 6 candidate parcels
   - **Unmatched:** no improved parcel within 800 ft
4. Reads every listing's own page for bedrooms, baths, guests and any license number typed into the description. It also checks the page of any listing missing from search: a page that still loads means it's still listed, and a 404 means it was removed.
5. Updates the history: first-seen and last-seen dates for each listing, plus new and delisted listings since the last scan. It then recomputes the KPIs and commits the data. GitHub Pages serves the result.

Only stays of 30 days or less are captured. Every result comes from searches for stays of 2 nights to 1 week, so listings with a 30+ night minimum never appear.

## Dashboard

- **KPIs:** active listings, likely STR accounts, new and delisted since the last scan, unmatched, plus a trend by scan
- **Breakdowns:** by match confidence, by area (the county's location areas) and by platform. Click a bar to filter.
- **Map:** matched parcel outlines and listing pins on Topo or Satellite basemaps. Town limits are shaded and excluded.
- **Search** by owner, address, account, parcel or listing name.
- **Detail panel:** owner, mailing address, property address, account, parcel, area, subdivision, tax district and listing info. It links to the [county property record](https://property.spatialest.com/co/gunnison) and to the listing.
- **CSV download** of whatever is currently filtered. Optionally limit it to the current map view.

## Repository layout

```
pipeline/run.py              monthly entry point (scrape -> match -> history -> site data)
pipeline/match.py            parcel matching, unincorporated / campsite / commercial filters
pipeline/platforms/airbnb.py Airbnb scraper (search results)
pipeline/platforms/airbnb_details.py  Airbnb listing pages (bedrooms, baths, license numbers, removed listings)
scripts/build_gis.py         converts the county shapefiles into data/gis/
data/gis/                    parcels (Feb 2026 county export), town limits, county outline
data/raw/YYYY-MM-DD/         raw scrape per run (gzipped)
data/history/                listings.json (master with first/last seen), runs.json (KPIs per run)
docs/                        the dashboard (GitHub Pages)
```

## Running it

```bash
pip install -r requirements.txt
python -m pipeline.run                    # full monthly run
python -m pipeline.run --rebuild-only     # regenerate docs/data without scraping
python scripts/build_gis.py /path/to/GISData   # after a new county GIS export
```

To serve the dashboard locally: `cd docs && python -m http.server 8790`.

Trigger a run by hand from **Actions → Monthly STR scan → Run workflow**.

## When it breaks

See [RUNBOOK.md](RUNBOOK.md). GitHub emails the repo owner when a run fails, including a partial (throttled) scan.

## Safety checks

- Airbnb sometimes throttles the scan by returning normal-looking pages with no results. Searches that come back empty are retried up to twice after a pause.
- If a platform returns less than 80% of its best count from the last 4 runs (likely partly blocked), nothing from that platform is marked delisted that run.
- A listing missing from a scan has its own page checked: if the page is gone (404/410) it is delisted right away; if the page still loads it stays active. If the page can't be read, it stays active and flagged until it is missing from **two full scans in a row**.
- `python -m pipeline.run --rematch --date YYYY-MM-DD` re-runs a saved scan and undoes what it did first. `python -m pipeline.run --rebuild-history` replays every saved scan from scratch (the old history is kept as `.json.bak`).
- If a platform fails, the run continues with the others. The dashboard's Sources box shows each platform's status.

## Roadmap

- **Vrbo** isn't scanned: it blocks automated access. In the hosted edition, Vrbo and other sites come from a team's Host Compliance export.
- More platforms: Booking.com vacation homes and property-manager sites.
- Done in the hosted edition: staff "confirm parcel", license-list upload and matching, mail-merge letters, real accounts.

## Notes

- Listing platforms' terms of service restrict automated access. Get IT and legal sign-off before production use.
- Airbnb deliberately offsets map pins, so parcel matches are leads to verify, not determinations.
