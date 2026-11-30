# JustGoUp places

Gyms and crags for the JustGoUp Garmin watch app. One file per region, listed in `regions.json` as `[id, name, centre lat, centre lon, file]` (Darmstadt: `places.json`). Every region is also built into the app, so the watch knows its places from the first start; you pick the region at the first start or in **Settings › Gym / crag › Region**. The watch downloads a newer copy of its region's file when you choose **Update gym list**, or every 3 months with **Auto-update** on. It matches your position on the watch (within 300 m). Nothing about your position is sent anywhere.

New region (requests come in as GitHub issues, "Region request" form): `python3 tools/build_places.py LAT LON RADIUS_KM "Name +50 km" places/<id>.json`, add it to `regions.json`, upload both, and rebuild the app so it is built in.

## Format

```json
{"version":1,"updated":"2026-11-30","region":"Darmstadt +50 km",
 "places":[["Boulderhaus Darmstadt",49.88,8.63642,"g"], ["Borstein",49.71425,8.67796,"c"]]}
```

Each place: `[name, latitude, longitude, "g" for gym or "c" for crag]`. Names longer than 31 characters are shortened on the watch. Keep the file under about 25 KB (roughly 500 places).

## Editing

- Fix a name, or add a place with its coordinates (right-click the spot in Google Maps to copy them).
- Update the `updated` date, commit, then choose **Update gym list** on the watch.

The first version was generated from OpenStreetMap (© OpenStreetMap contributors, ODbL) with `tools/build_places.py` in the app's repository.

## Requests

People ask for a region or a fix through the issue forms in `.github/ISSUE_TEMPLATE` ("Region request", "Fix or add a place"). A new region only needs its file and a line in `regions.json`: watches pick it up under **Region › More regions** without an app update.
