# JustGoUp places

Climbing gyms for the JustGoUp Garmin watch app, one file per region. A region follows an official border and is named by its code: **DE-HE** (Hessen, ISO 3166-2, file `de-he.json`) for a region of a big country, **AT-ALL** (file `at-all.json`) for a whole small country. Each list stays under about 200 gyms, so it fits the watch's memory and downloads. `regions.json` lists them as `[id, name, lat, lon, file]`, where lat/lon is the middle of the region's gyms (the watch lists the nearest regions first).

Every region is also built into the app, so the watch knows its gyms from the first start; you pick the region at the first start or in **Settings › Gym / crag › Region**. The watch downloads a newer copy of its region's file when you choose **Update gym list**, or every 3 months with **Auto-update** on. It matches your position on the watch (within 300 m). Nothing about your position is sent anywhere.

`places.json` is the old "Darmstadt +50 km" list, kept so watches from before regions followed borders still update; it holds the DE-HE gyms, and newer app versions move those watches to DE-HE.

## New region

Requests come in as GitHub issues ("Region request": country and region). In the app's repository:

```bash
python3 tools/build_regions.py DE-HE        # add the code to REGIONS in the script first
```

It writes `places/<code>.json` and updates `regions.json`; upload both. Watches pick a new region up under **Region › More regions** without an app update; the next app build also builds it in.

## Format

```json
{"version":1,"updated":"2026-12-03","region":"DE-HE",
 "places":[["Boulderhaus Darmstadt",49.88,8.63642]]}
```

Each gym: `[name, latitude, longitude]`. (Older files had a fourth value, "g" or "c"; the watch ignores it.) Names longer than 31 characters are shortened on the watch.

## Editing

- Fix a name, or add a gym with its coordinates (right-click the spot in Google Maps to copy them).
- Update the `updated` date, commit, then choose **Update gym list** on the watch.

The lists are generated from OpenStreetMap (© OpenStreetMap contributors, ODbL) with `tools/build_regions.py` in the app's repository.

## Requests

People ask for a region or a fix through the issue forms in `.github/ISSUE_TEMPLATE` ("Region request", "Fix or add a place").
