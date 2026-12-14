# Map service

The `services/map` module holds the map style assets: the colour palette, its loader, the legend payload and the contrast gate.

Draft reference pages for the MAP features. Feature 25 (palette) is in PR #243; this set covers the remaining features.

- [Viewport endpoint and cache](reference/viewport.md) — Feature 24: draft, planned. Includes the Feature 21 viewport-e2e emphasis (`test/obj2/viewport-e2e`).
- [Road style and legend](reference/road-legend.md) — Feature 26: draft.
- [Clustering](reference/cluster.md) — Feature 27: draft, planned.
- [MVT tile endpoint](reference/mvt-tiles.md) — Feature 28: draft, planned.
- [Stale grey rendering](reference/stale-render.md) — Feature 29: draft.
- [How the MAP features are tested](testing.md) — the command for each suite, the last real result, and what is not run.

## Objective 1 pages that the map depends on

The map reads data that Objective 1 produces. These two pages complete the set for
Features 21 to 29:

- PostGIS schema and seeding — Feature 21, the `locations` schema. The page is
  `docs/locations/reference/postgis.md`, in PR #324, so it is named here, not
  linked.
- [MQTT ingestion](../locations/reference/mqtt-ingest.md) — Feature 22, bin telemetry
  into the `locations` schema. Planned, no code.
- [Staleness TTL](../locations/reference/staleness.md) — Feature 23, when a report
  counts as stale. Specification only, PR #271.
