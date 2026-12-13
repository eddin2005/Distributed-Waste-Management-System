# Map view and filters — frontend (Feature 40)

**Service:** none (edge/CDN frontend) · **Owner (IMP):** not yet confirmed · **DOC:** Asiru Abdullahi Yakubu (ICTU20261113, @eddin2005) · **Status:** draft — planned, no code on this branch yet

## Purpose

Feature 40 is the operator's map screen. It shows the viewport data (Feature 24) or tiles (Feature 28) on a real map, applies the palette (Feature 25), draws roads and the legend (Feature 26), and offers the Objective 2 filters: amount bucket, road condition, waste type, freshness, and request status.

## Where it fits

```mermaid
flowchart LR
  Operator --> Fe[dashboard map view<br/>Feature 40]
  Fe -->|"bbox + zoom + filters"| Viewport[viewport endpoint<br/>Feature 24]
  Fe -.->|"or vector tiles"| Tiles[MVT tiles<br/>Feature 28]
  Fe --> Palette[palette tokens<br/>Feature 25]
  Fe --> Legend[legend<br/>Feature 26]
```

Feature 40 depends on Feature 24 (`SUB_MODULES.md`, Group 8, Week 5). It is an edge artefact: no new backend container.

## API

No new HTTP API. This feature is a **client** of Feature 24 (or Feature 28). Its contract is the calls it makes:

| Call | From | Notes |
|---|---|---|
| Viewport request with `bbox`, `zoom`, filters | Feature 24 | Debounce pan/zoom; cancel stale requests |
| Vector tile source | Feature 28 | Bucket names in, palette colours out |
| `Palette.legend()` payload | Feature 25/26 | One call gives the whole legend |

Cases the spec cannot show: how fast the map must refetch after pan/zoom, what happens offline, and how filter state survives a reload. The owner must record these here.

## Data model

No tables. Client state only: current bounds, zoom, active filters, and layer visibility. The frontend never writes a colour itself — every style comes from the palette tokens.

## Configuration

Planned — confirm names with the owner.

| Variable | Required | Default | Meaning |
|---|---|---|---|
| `VITE_MAP_API_URL` (or owner equivalent) | yes | none | Gateway URL for the viewport/tiles |
| Basemap style URL | yes | none | Reference basemap the palette composites over |

## Errors

| When | Behaviour |
|---|---|
| Viewport request fails | Show a visible error state; keep the last good map — never a blank screen with no message |
| Palette/legend payload missing | Fail loud in development; do not invent colours |
| Unknown bucket or road id in data | Render the `unknown` fallback and report it; never guess |

## Run and test locally

Planned. The TEST deliverable is `test/obj2/fe-map-e2e`. Before/after screenshots are required by `.github/PULL_REQUEST_TEMPLATE.md`: low zoom (clustered), high zoom (unclustered), legend checked for both dimensions, greyscale/colour-vision check.

```bash
# planned — to be filled from the owner's branch
```

## Limits and known gaps

- Marker glyphs need a sprite atlas or inline SVG per glyph id; MapLibre cannot draw an arbitrary vector glyph from a data property, so `marker_glyph` must map to a symbol layer (palette page, Limits).
- `cross-hatch` roads need two offset dashed lines (Feature 26).
- Stale reports must render grey via the `unknown` bucket (Feature 29).
- Clusters (Feature 27) must show the worst bucket and the count.
- Owner (IMP) not yet confirmed. DOC deliverable: `docs/obj2/fe-map-guide`.

## Related

- [Viewport endpoint and cache](viewport.md) (Feature 24)
- [Palette loader and style tokens](palette.md) (Feature 25)
- [Road style and legend](road-legend.md) (Feature 26)
- Catalogue entry: `SUB_MODULES.md`, Group 8, Feature 40 (`feat/obj2/fe-map`, ED/CDN, depends on 24)
