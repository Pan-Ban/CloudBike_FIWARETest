# NGSI-LD entity model

CloudBike uses the FIWARE Smart Data Model
[`AirQualityObserved`](https://github.com/smart-data-models/dataModel.Environment/tree/master/AirQualityObserved)
for each sensor reading received from an ESP32 device.

## Entity shape

```json
{
  "id": "urn:ngsi-ld:AirQualityObserved:cloudbike:<bike-id>:<iso-timestamp>",
  "type": "AirQualityObserved",
  "dateObserved": { "type": "Property",
    "value": { "@type": "DateTime", "@value": "<iso-timestamp>" } },
  "PM2.5":               { "type": "Property", "value": 8.3,     "unitCode": "GQ"  },
  "PM10":                { "type": "Property", "value": 12.7,    "unitCode": "GQ"  },
  "temperature":         { "type": "Property", "value": 22.45,   "unitCode": "CEL" },
  "atmosphericPressure": { "type": "Property", "value": 1008.32, "unitCode": "A97" },
  "baroAltitude":        { "type": "Property", "value": 42.0,    "unitCode": "MTR" },
  "vocRaw":              { "type": "Property", "value": 38200 },
  "location": { "type": "GeoProperty",
    "value": { "type": "Point", "coordinates": [<lng>, <lat>] } },
  "@context": [
    "https://smart-data-models.github.io/dataModel.Environment/context.jsonld",
    "https://uri.etsi.org/ngsi-ld/v1/ngsi-ld-core-context.jsonld"
  ]
}
```

## Rules

- `id` must be a URI. We use the URN form with the bike identifier and
  the observation timestamp so IDs are unique per reading.
- Timestamps are ISO 8601 UTC with trailing `Z`.
- `location.coordinates` is `[longitude, latitude]` (GeoJSON order).
- Attributes whose source sensor is reporting unavailable (sentinel
  values `-1.0`, `-100.0`, `-1000.0`, `0`) are omitted from the entity.
- `vocRaw` is a custom attribute — SGP40 raw value, 10000..60000 range.
  Not defined in the standard `AirQualityObserved` schema.
- Unit codes follow UN/CEFACT Rec 20: `GQ` = μg/m³, `CEL` = °C,
  `A97` = hPa, `MTR` = metre.

## Endpoints

All paths relative to `http://<server>:1026`.

| Method | Path                                            | Purpose                     |
| ------ | ----------------------------------------------- | --------------------------- |
| POST   | `/ngsi-ld/v1/entities`                          | Create a new entity         |
| GET    | `/ngsi-ld/v1/entities/<urn-id>`                 | Fetch one entity            |
| GET    | `/ngsi-ld/v1/entities?type=AirQualityObserved`  | List entities of a type     |
| DELETE | `/ngsi-ld/v1/entities/<urn-id>`                 | Delete an entity            |

## Required headers

For POST:
- `Content-Type: application/ld+json`

For GET with short attribute names:
- `Link: <https://smart-data-models.github.io/dataModel.Environment/context.jsonld>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"`
- `Accept: application/ld+json`

## Smoke test

```bash
curl -X POST http://localhost:1026/ngsi-ld/v1/entities \
  -H "Content-Type: application/ld+json" \
  -d @sample-entity.json

curl -s "http://localhost:1026/ngsi-ld/v1/entities?type=AirQualityObserved&limit=10" \
  -H 'Link: <https://smart-data-models.github.io/dataModel.Environment/context.jsonld>; rel="http://www.w3.org/ns/json-ld#context"; type="application/ld+json"'
```