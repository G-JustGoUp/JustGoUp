# JustGoUp places

Climbing gyms for the JustGoUp Garmin watch app, one file per region. A region joins neighbouring official areas (states, regions, countries) along official groupings, so each list holds up to about 200 gyms: few lists, each small enough for the watch's memory. Examples: **DE South-West** (`de-sw.json`: Baden-Württemberg, Hessen, Rheinland-Pfalz, Saarland), **Benelux** (`benelux.json`), **AT Austria** (`at-all.json`). `regions.json` lists them as `[id, name, lat, lon, file]`, where lat/lon is the middle of the region's gyms (the watch lists the nearest regions first).

The files are served at `https://justdostuff.eu/justgoup/data/<file>` (JustGoUp 1.0.8 and later) and, for older app versions, on GitHub Pages (`https://g-justgoup.github.io/JustGoUp/<file>`). This repository is the only copy to edit: pushing to `main` updates both within 15 minutes (`.cpanel.yml`).

The app knows the region names (`regions.json` is built in); a region's file downloads through the phone when you pick it at the first start or in **Settings › Gym Selection › Region**, so the watch holds only its own region. The watch downloads a newer copy of its region's file when you choose **Update gym list**, or every 3 months with **Auto-update** on. It matches your position on the watch (within 300 m). Nothing about your position is sent anywhere.

Older files, kept so watches with older app versions still update (not listed in `regions.json`): the 16 German state lists (`de-he.json` …, JustGoUp 1.0.3) and `places.json` (the "Darmstadt +50 km" list, now the Hessen gyms). JustGoUp 1.0.4 moves those watches to the list their state is in.

## Coverage

| Area | Lists |
|---|---|
| Germany | DE South-West, DE South-East, DE North |
| Austria, Switzerland, Liechtenstein | AT Austria, CH Switzerland (with LI) |
| France | FR North-East, FR West, FR Centre-East, FR South |
| Italy (with San Marino, Malta) | IT North-West, IT North-East, IT Centre-South |
| Spain, Portugal, Andorra | ES East + AD, ES West + PT |
| United Kingdom, Ireland | GB North + IE, GB South + Wales |
| Rest of Europe | Benelux, Nordics, Central Europe (CZ SK HU), PL, Baltics + Belarus, South-East Europe |
| United States | US Northeast, US Midwest, US South, US Mountain, US Pacific (Census regions; the West split into its two divisions) |
| Canada | CA Canada |

Another country or a missing gym? Use the issue forms (see Requests below).

## New region

Requests come in as GitHub issues ("Region request": country and region). In the app's repository:

```bash
python3 tools/build_regions.py DE-HE        # one part per official area (add its code to REGIONS first)
python3 tools/build_groups.py               # joins the parts into the lists (GROUPS) and writes regions.json
```

Parts go to `tools/region_parts/` (not published); `build_groups.py` writes the lists and `regions.json` here; upload them. England has no complete region boundaries on the map: `tools/split_england.py` splits it into North (with the Midlands) and South by county. Watches pick a new region up under **Region › More regions** without an app update; the next app build also builds it in.

## Format

```json
{"version":1,"updated":"2026-12-04","region":"DE South-West",
 "places":[["Boulderhaus Darmstadt",49.88,8.63642]]}
```

Each gym: `[name, latitude, longitude]`. (Older files had a fourth value, "g" or "c"; the watch ignores it.) Names longer than 31 characters are shortened on the watch.

## Editing

- Fix a name, or add a gym with its coordinates (right-click the spot in Google Maps to copy them).
- Update the `updated` date, commit, then choose **Update gym list** on the watch.

The lists are generated from OpenStreetMap (© OpenStreetMap contributors, ODbL) with `tools/build_regions.py` and `tools/build_groups.py` in the app's repository.

## Requests

People ask for a region or a fix through the issue forms in `.github/ISSUE_TEMPLATE` ("Region request", "Fix or add a place").

## App version

`app-version.json` holds the JustGoUp version live in the Connect IQ Store, e.g. `{"v":"1.0.4"}`.
From 1.0.4 the watch reads it through the phone (1.0.4–1.0.5: once a day; from 1.0.6: at every app start) and shows "Update … in Connect IQ" on its
start screen when the store has a newer version. Change it only after Garmin has approved the new version.
