# CloudBike Backend

FIWARE backend for the [CloudBike](https://github.com/ExcellCity/CloudBikeApp)
project — Orion-LD context broker and MongoDB, deployed via Docker Compose.

The CloudBike mobile app converts each sensor reading into an NGSI-LD
`AirQualityObserved` entity and POSTs it to the Orion-LD broker on port
1026. The broker stores entities in MongoDB and exposes them via the
NGSI-LD REST API for queries (by type, by ID, by time range, by location).

## Architecture

```
┌──────────────────┐    HTTP    ┌──────────────┐
│  Flutter app     │ ────────►  │  Orion-LD    │
│  (NGSI-LD POST)  │            │   :1026      │
└──────────────────┘            └──────┬───────┘
                                       │
                                       ▼
                                ┌──────────────┐
                                │  MongoDB     │
                                │   :27017     │
                                └──────────────┘
```

## Prerequisites

- Linux host with Docker 24+ and Docker Compose v2+
- User in the `docker` group (no sudo required for compose commands)
- Port `1026` available on the host (Orion-LD)
- Port `27017` available on `localhost` (MongoDB; not exposed externally)
- **CPU with AVX support OR pinning to MongoDB 4.4** — see *Caveats* below

## Usage

```bash
docker compose up -d       # start stack
docker compose ps          # check health (both should be 'healthy')
docker compose logs -f     # follow logs
docker compose down        # stop stack
docker compose down -v     # stop AND delete all data (use with care)
```

First start downloads ~300 MB of images (Orion-LD + MongoDB) and takes
~30–60 seconds. Both containers expose healthchecks; `docker compose ps`
should show both as `(healthy)` within ~1 minute.

## Smoke test

```bash
curl http://localhost:1026/version
```

Returns a JSON blob with the Orion-LD version, uptime, etc. If the broker
is reachable from outside the host (e.g. via VPN), substitute the host's
IP for `localhost`.

## Caveats

### MongoDB version

This compose file pins MongoDB to **4.4** rather than a recent 6.x or 7.x
release. MongoDB 5.0+ requires a CPU with AVX support, and the team's
internal server lacks AVX. Mongo 4.4 is functionally sufficient for
Orion-LD's storage needs.

If your host CPU does support AVX:

```bash
grep -o 'avx[^ ]*' /proc/cpuinfo | sort -u
```

You can bump `MONGO_DB_VERSION` in `.env` to `7.0` (or similar) and the
healthcheck will need updating from the legacy `mongo` shell to `mongosh`.

### Healthcheck

The MongoDB healthcheck uses the legacy `mongo` shell because `mongosh`
isn't shipped with the 4.4 image. If you upgrade MongoDB you'll need to
adjust `docker-compose.yml` accordingly.

### Cleartext HTTP

The setup uses plain HTTP without TLS. Acceptable for development on a
private/VPN-only network. A production deployment should put a reverse
proxy (nginx, Caddy, traefik) in front of Orion-LD with proper TLS.

## Files

```
.
├── docker-compose.yml      Orion-LD + MongoDB services + healthchecks
├── .env                    Pinned versions, ports, log level
├── .gitignore              Local override files
└── docs/
    └── ngsi-ld.md          Entity model, endpoints, headers, examples
```

## NGSI-LD entity model

CloudBike entities follow the FIWARE Smart Data Model
[`AirQualityObserved`](https://github.com/smart-data-models/dataModel.Environment/tree/master/AirQualityObserved),
extended with a custom `vocRaw` attribute for the SGP40 sensor's raw VOC
signal. See [`docs/ngsi-ld.md`](docs/ngsi-ld.md) for the full schema,
endpoints, and example curl requests.

## Counting and querying entities

A few one-liners that come up often during development. All assume Orion-LD
is on `localhost:1026`.

Total count of `AirQualityObserved` entities:

```bash
python3 - <<'PY'
import urllib.request, json, urllib.parse
url = "http://localhost:1026/ngsi-ld/v1/entities"
headers = {"Link": '<https://smart-data-models.github.io/dataModel.Environment/context.jsonld>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"'}
total, offset = 0, 0
while True:
    qs = urllib.parse.urlencode({"type":"AirQualityObserved","limit":1000,"offset":offset})
    req = urllib.request.Request(f"{url}?{qs}", headers=headers)
    batch = json.load(urllib.request.urlopen(req))
    if not batch: break
    total += len(batch)
    offset += 1000
print(f"Total: {total}")
PY
```

Geo query (entities within 5 km of a point):

```bash
curl -s "http://localhost:1026/ngsi-ld/v1/entities?type=AirQualityObserved&georel=near;maxDistance==5000&geometry=Point&coordinates=%5B-1.13,37.99%5D" \
  -H 'Link: <https://smart-data-models.github.io/dataModel.Environment/context.jsonld>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"' \
  | python3 -m json.tool
```

Delete one entity (replace `<id>`):

```bash
curl -X DELETE "http://localhost:1026/ngsi-ld/v1/entities/<id>"
```

## Status

This is a **development / test deployment**. It is not production-hardened:
no TLS, no authentication on the broker, no backup/retention policy on
MongoDB, no Mintaka/historical store. Suitable for proving out the data
pipeline; not suitable for handling real PII or long-term operation.

## License

_[TBD]_
