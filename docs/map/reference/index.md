# Map service reference

Reference pages for the `services/map` module.

- [Viewport endpoint and cache](viewport.md) — Feature 24: `GET /v1/viewport`, GeoJSON, Redis cache. Owner guide PR #153.
- [Road style and legend](road-legend.md) — Feature 26: road condition patterns, casing, and the legend payload. Owner @nyetam802.
- [Clustering](cluster.md) — Feature 27: low-zoom cluster bubbles from the viewport response. Draft, planned.
- [MVT tile endpoint](mvt-tiles.md) — Feature 28: `GET /v1/api/tiles/{z}/{x}/{y}.mvt`, tenant JWT. Owner @cheerybrilliant, PR #268.
- [Stale grey rendering](stale-render.md) — Feature 29: reports older than the TTL render as `unknown`. Draft.
- [Map view and filters (frontend)](fe-map.md) — Feature 40: the operator map screen. Draft, planned.
