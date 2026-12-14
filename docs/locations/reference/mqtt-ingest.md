# MQTT ingestion (Feature 22)

**Service:** `mqtt-bridge` (planned) · **Owner (IMP):** not named in the catalogue · **Status:** planned — no code found

!!! warning "This page describes a planned feature"
    I found no implementation for Feature 22. The catalogue gives it the branch
    `feat/obj1/mqtt-ingest` and the container `mqtt-bridge`, but that branch is
    empty at `b65013d`. There is no pull request with MQTT in its title, and no
    service folder for a bridge. Every behaviour below is a plan, not something
    you can run today.

## Purpose

Feature 22 is the only feature that accepts telemetry from smart bins. It is the
boundary between the physical world and the database: a bin publishes a fill
level to an MQTT topic, the bridge turns that message into a waste-location row,
and the rest of the system reads the row like any other report.

The catalogue puts it in Group 4 (Locations), Objective 1, Week 4, and makes it
depend on Feature 21, because the row it writes needs the `locations` schema.

## Where it fits

```mermaid
flowchart LR
  Bin["Smart bin<br/>ultrasonic sensor"] -->|"publish"| Broker["Mosquitto broker"]
  Broker -->|"subscribe"| Bridge["mqtt-bridge<br/>Feature 22 (planned)"]
  Bridge -->|"insert source = iot_bin"| DB[(locations.waste_locations<br/>Feature 21)]
  DB --> API["Report API<br/>Feature 18"]
```

The bridge is a separate deployable because a broker restart must not stop the
report API, and a burst of telemetry must not slow a citizen report.

## What exists today

Only the configuration and the words around it exist. These are real values from
`.env.example`:

| Variable | Value in `.env.example` | Meaning |
|---|---|---|
| `MQTT_HOST` | `mosquitto` | Broker host name in compose |
| `MQTT_PORT` | `1883` | Plain MQTT port; no TLS port is defined |
| `MQTT_USERNAME` | empty | Broker user |
| `MQTT_PASSWORD` | empty | Broker password |
| `MQTT_TOPIC_BINS` | `dwms/bins/+/telemetry` | Subscription pattern, one wildcard segment |
| `MQTT_CLIENT_ID` | `locations-ingest` | Client id the bridge would connect with |

`README.md` names Mosquitto as the IoT ingestion broker, and `CONTRIBUTING.md`
lists `simulator/iot_bins/` with `paho-mqtt` to generate test telemetry. Neither
file defines a payload.

## Planned behaviour

1. Connect to the broker with `MQTT_CLIENT_ID`, `MQTT_USERNAME` and
   `MQTT_PASSWORD`.
2. Subscribe to `MQTT_TOPIC_BINS` and read `bin_id` from the wildcard segment.
3. Parse the payload and map it to one `locations.waste_locations` row with
   `source = 'iot_bin'`, `bin_id` from the topic, and `geom` from the payload
   position, in longitude/latitude order (SRID 4326).
4. Reject a message that has no position or no fill value, and log the reason.
5. Acknowledge the message only after the insert commits, so a broker retry does
   not lose a reading.

Everything in that list is a proposal. None of it is implemented.

## Planned contract

No payload contract exists. The fields the schema needs are `bin_id`,
`fill_percentage` (0–100), `amount_bucket`, `observed_at`, and a position. A
message would carry at least:

```json
{
  "bin_id": "BIN-YDE-001",
  "fill_percentage": 5,
  "lat": 3.8667,
  "lon": 11.5167,
  "observed_at": "2026-12-01T10:00:00Z"
}
```

This is an example of what the bridge would need, not an agreed format. A
contract belongs in `docs/api/`, and it is **planned**.

## Errors and failure modes (planned)

| Condition | Expected behaviour |
|---|---|
| Unknown or malformed payload | Log and drop the message; do not insert |
| Fill level outside 0–100 | Drop the message; the database check would reject it anyway |
| Database down | Do not acknowledge; let the broker redeliver |
| Duplicate delivery | Insert once; a retry must not create a second row |

The duplicate case needs a key. Feature 21 has a partial unique index on
`(tenant_id, idempotency_key)`, so a bridge that sets `idempotency_key` from the
bin id and `observed_at` would be safe. That mapping is **planned**.

## Testing

No test file exists. The TEST deliverable is `test/obj1/mqtt-e2e`, and the DOC
deliverable is `docs/obj1/mqtt-adr`; both are **planned**. A useful first test
would publish one message to a local Mosquitto and check that exactly one row
lands in `locations.waste_locations`.

## Limits and known gaps

- **No code.** No branch, no service folder, no pull request.
- **No payload contract.** The example above is a sketch.
- **No authentication design.** The username and password variables exist; no
  policy does.
- **No TLS port.** Only `1883` is defined; a production broker would need `8883`.
- **No owner.** The catalogue names the branch, not a person.

## Related

- Catalogue entry: `SUB_MODULES.md`, Group 4, Feature 22 (`feat/obj1/mqtt-ingest`,
  `test/obj1/mqtt-e2e`, `docs/obj1/mqtt-adr`, container `DS mqtt-bridge`,
  depends on 21, Week 4).
- Schema this feature writes to: `docs/locations/reference/postgis.md`
  (Feature 21, PR #324). That page is on a different branch, so it is named here,
  not linked.
- Configuration: `.env.example`, section "MQTT broker".
- Staleness that follows a late reading: `docs/locations/reference/staleness.md`
  (Feature 23).
