# tripized-events

The weekend events list for [tripized.com](https://tripized.com).

Every Wednesday a scheduled Claude task researches the coming Friday–Sunday across
Florida, checks each event against the organizer's or venue's own page, and saves
the list here as `events.json`. The Tripized plugin (2.44.0 and later) reads this
file twice a day and adds the events to the site; listed events delete themselves
a week after they end.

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
