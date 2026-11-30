# JustGoUp places

Gyms and crags for the JustGoUp Garmin watch app. The watch downloads `places.json` only when you choose **Settings › Gym / crag › Update gym list**, then matches your position against it on the watch (within 300 m). Nothing about your position is sent anywhere.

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
