# gtfs-staging

Beta GTFS feed for the Regional Transportation District (RTD), Denver, CO. Published here for third-party trip planners and transit apps to test upcoming schedule changes, fare updates, and route modifications **before** they are deployed to the production feed.

> ⚠️ **This is not the production feed.** Do not use it for consumer-facing routing or public trip planning. The production RTD GTFS feed, along with data terms and contact information, is published at: https://www.rtd-denver.com/open-records/open-spatial-information/gtfs

## Fetching the latest beta feed

The latest beta feed is always available at a stable URL that redirects to the most recent release artifact:

```
https://github.com/rideRTD/gtfs-staging/releases/latest/download/gtfs.zip
```

For historical builds and release notes describing what changed in each beta, see [Releases](https://github.com/rideRTD/gtfs-staging/releases).

Beta builds are published on an as-needed basis to support partner testing of upcoming service changes. There is no fixed cadence — long quiet periods between releases are normal.

## What's in the feed

A standard GTFS archive following the [GTFS specification](https://gtfs.org/schedule/reference/), including:

- **Schedule:** `agency`, `stops`, `routes`, `trips`, `stop_times`, `calendar_dates`, `shapes`, `feed_info`
- **Fares (GTFS-Fares V2):** `fare_products`, `fare_leg_rules`, `fare_transfer_rules`, `areas`, `networks`, `route_networks`

## Reporting issues

Please open a [GitHub issue](https://github.com/rideRTD/gtfs-staging/issues) for validation errors, routing anomalies, fare-matching problems, or feed structure questions.
