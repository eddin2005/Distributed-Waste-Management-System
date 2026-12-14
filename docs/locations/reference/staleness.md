# Staleness TTL (Feature 23)

**Service:** `locations` (spec) · **Owner (IMP):** @chillanicole-cell · **Status:** specification only — one OpenAPI draft, no code

## Purpose

A report must not look fresh forever. Feature 23 answers one question for every
report: is this still current, or has nobody updated it for too long? The map
then renders an old report in the palette's grey `unknown` bucket (Feature 29),
so an "overflow" colour is never trusted after the fact.

The catalogue puts Feature 23 in Group 4 (Locations), Objective 1, Week 5, and
makes it depend on Feature 21. Its container is `DB` and its deploy type is `J`,
which means a scheduled job.

## Where it fits

```mermaid
flowchart LR
  Report["locations.waste_locations<br/>Feature 21"] --> Rule["staleness rule<br/>Feature 23"]
  Clock["now() and TTL<br/>7 days"] --> Rule
  Rule -->|"is_stale"| API["Report API<br/>Feature 18"]
  API --> Map["Map<br/>Feature 29 grey"]
```

## What exists today

One file, from PR #271 by @chillanicole-cell on branch
`feat/obj1/chilla-nicole-nangsinnyuy/staleness` (commits `404c380` and `fc84e95`):

`docs/api/locations-staleness.yaml`, OpenAPI 3.1, version 0.2.0.

The draft adds to the report API of Feature 18, and does not redefine `/reports`:

| Item | In the draft |
|---|---|
| `GET /reports?stale=true|false` | Filter: `true` stale only, `false` fresh only, omitted both |
| `is_stale` | Read-only boolean on every report |
| `GET /staleness/config` | Returns `ttl_days`, integer, minimum 1, default 7 |
| Rule | `is_stale = status IN (open, collection_requested) AND now() - updated_at > TTL` |
| Finished reports | `collected` and `invalid` are never stale |
| Storage | Nothing is written; the flag is computed on read |

The PR contains no code. "How it was tested" in its body says: commands run, none.

## TTL values in the repository

The value 7 days appears in three places that must agree. They do not use the
same name, and one uses hours:

| Source | Setting | Value |
|---|---|---|
| `.env.example` | `REPORT_STALENESS_TTL_DAYS` | `7` |
| Feature 23 draft spec | `STALENESS_TTL_DAYS` | default `7` |
| Palette (Feature 25) | `staleness.ttl_hours` | `168` (= 7 days) |

The two environment names differ. A service that reads the wrong one would fall
back to its default and still look correct, which hides the defect. One name
must win; that is an open decision, not a documented fact.

## Two conflicts with Feature 21

The draft was written before the schema in commit `1921eb6` landed, and the two
disagree on names:

| Topic | Feature 23 draft | Feature 21 schema |
|---|---|---|
| Status values | `open`, `collection_requested`, `collected`, `invalid` | `active`, `stale`, `resolved`, `rejected` |
| Time field | `updated_at` | `observed_at` for when the waste was seen, `updated_at` for the last write |

The schema also stores `status = 'stale'` as a value, while the draft computes
staleness and stores nothing. Both cannot be true at once. The team must pick
one rule:

1. **Computed on read** (the draft): no column changes, no job, always current.
2. **Stored flag** (what the catalogue implies): a job sets `status = 'stale'`
   on rows older than the TTL.

This page does not pick a winner.

## Testing

No test file exists. The TEST deliverable is `test/obj1/staleness-e2e`; it is
**planned**. A first test would create one report older than the TTL and one
newer, then check `is_stale` is `true` and `false` and that a `collected` report
is never stale. That test also needs a live database, because the rule uses
`now()`.

## Configuration

| Variable | Where | Default | Meaning |
|---|---|---|---|
| `REPORT_STALENESS_TTL_DAYS` | `.env.example` | `7` | Days before a report renders as stale |
| `STALENESS_TTL_DAYS` | Feature 23 draft spec | `7` | Same value under a different name |
| `ttl_days` | `GET /staleness/config` response | `7` | What a client reads back |

## Limits and known gaps

- **Specification only.** No implementation, no job, no test.
- **Status names do not match** the Feature 21 enums.
- **Time field is undecided:** `updated_at` or `observed_at`.
- **Two environment names** for one TTL.
- **One global TTL.** Per-tenant TTL is an open question in the draft.
- **Job or computed flag** is undecided, and the catalogue expects a job.

## Related

- Draft contract: `docs/api/locations-staleness.yaml` on PR #271 (base
  `feat/obj1/staleness`).
- Schema: `docs/locations/reference/postgis.md` (Feature 21, PR #324). That page
  is on a different branch, so it is named here, not linked.
- Grey rendering that consumes this state: `docs/map/reference/stale-render.md`
  (Feature 29).
- Palette TTL: `docs/map/reference/palette.md` on the palette branch, PR #243.
- Catalogue entry: `SUB_MODULES.md`, Group 4, Feature 23
  (`feat/obj1/staleness`, `test/obj1/staleness-e2e`, `docs/obj1/staleness-guide`,
  container `DB`, depends on 21, Week 5).
