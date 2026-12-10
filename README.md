# tripized-events

The weekend events list for [tripized.com](https://tripized.com).

Two lists live here, both in the same format:

- `events.json`: every Wednesday a scheduled Claude task researches the coming
  Friday–Sunday across Florida and replaces this file.
- `shows.json`: once a month a scheduled Claude task lists the next three months of
  shows at the theaters on the site (see `theaters.tsv`) and replaces this file.

The Tripized plugin reads `events.json` (2.44.0 and later) and `shows.json` (2.45.0
and later) twice a day and adds the events to the site. Pasting the same event twice
updates it instead of doubling it, because events are matched on name + date + venue;
listed events delete themselves a week after they end.

Reference files: `places.tsv` (every attraction: name, region, area),
`theaters.tsv` (the theaters, with the exact venue names already used in listings)
and `bundled-shows.tsv` (the 792 show dates already built into the plugin, Dec 10,
2026 to Mar 7, 2027: date, name, venue, place). Shows in `bundled-shows.tsv` are
already on the site, so `shows.json` leaves them out unless one is cancelled (then a
row with the same name, date and venue plus `"cancel": true`). The weekend list
leaves theater, ballet, opera and symphony shows at the `theaters.tsv` venues to
`shows.json`. These files are exported from the site; refresh them when places are
added.

## Format

```json
{
  "batch": "2026-12-18",
  "updated": "2026-12-16",
  "events": [
    {
      "name": "Santa Fest",
      "dates": ["2026-12-19", "2026-12-20"],
      "time": "13:00",
      "end": "17:00",
      "venue": "Curtis Hixon Waterfront Park",
      "address": "600 N Ashley Dr, Tampa, FL 33602",
      "region": "tampabay",
      "kind": "festival",
      "price": "Free",
      "url": "https://organizer.example/page",
      "place": "Exact Tripized attraction name (optional)",
      "pick": true,
      "blurb": "One or two plain sentences.",
      "img": "https://upload.wikimedia.org/... (free-license only, optional)",
      "credit": "Photo: Author / CC BY-SA 4.0"
    }
  ]
}
```

- `date` (one day) or `dates` (a list), as `YYYY-MM-DD`. Times are 24-hour `HH:MM`.
- `region`: tampabay, orlando, spacecoast, northeast, northcentral, panhandle, southwest, southeast, keys.
- `kind`: music, sports, arts, family, festival, market, food, comedy, outdoors, other.
- `place` must match a name in `places.tsv` exactly (name, region, area; exported from the site). Linked events get an "Add to my day" button and borrow the place's photo.
- Add `"cancel": true` to a row (same name, date and venue) to remove an event from the site.

Editing this file by hand works too: the site picks up the change within about 12 hours,
or right away with **Attractions › Events › Paste events › Save and check now**.
