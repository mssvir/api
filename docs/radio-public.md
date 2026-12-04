# MSSV Public Radio API

Canonical origin: `https://api.mssv.ir`. Four unauthenticated, read-only GET endpoints are separate from the 53-operation authenticated Machine API under `/v1/`. Send `Accept: application/json`; no token or cookies are needed. Examples below are illustrative, not live station data.

| Method and path | Purpose |
|---|---|
| GET /radio/endpoints | Public endpoint filenames |
| GET /radio/listeners | Public live listener snapshot |
| GET /radio/directory | Public endpoint filenames and display names |
| GET /radio/history | Public listener history across 11 ranges |

## Endpoint directory

`GET /radio/endpoints` returns a JSON array, for example `["radio-one.mp3","radio-two.mp3"]`. Names match `^[A-Za-z0-9_-]{1,80}\.mp3$`. An available but empty catalog returns `[]`. Only currently public eligible endpoints are included.

## Live listener counts

`GET /radio/listeners`

```json
{"total":18,"endpoints":{"radio-one.mp3":11,"radio-two.mp3":7},"generated_at":1790000000,"stale":false}
```

`generated_at` is the Unix timestamp of the aggregate (0 if no sample); `stale` indicates fresh data is unavailable. Do not treat stale or absent data as proof of zero listeners. Fresh snapshots expire after 15 seconds.

## Named directory

`GET /radio/directory`

```json
{"ok":true,"directory":[{"endpoint":"radio-one.mp3","display_name":"Example Radio"}]}
```

`directory` contains at most 256 public stations; display names can contain Unicode, including Persian. Use `endpoint` as the station identifier, not the display name.

## Historical listener counts

`GET /radio/history?range=24h&endpoint=radio-one.mp3`

| Query parameter | Type | Meaning |
|---|---|---|
| range | string, optional | Default `24h`; allowed: `1h`, `3h`, `6h`, `12h`, `24h`, `1w`, `1mo`, `3mo`, `6mo`, `1y`, `2y` |
| endpoint | string, optional | A currently public filename from the directory; omit or pass an empty string for public aggregate history |

Unknown query parameters are rejected. Calendar-based month/year ranges use UTC. Short ranges through 24h use minute observations; longer ranges use genuine hourly archive observations with bounded sampling. Historical data is not backfilled.

A successful response has these fields:

| Field | Type / meaning |
|---|---|
| ok | boolean, true |
| window | selected range string |
| window_seconds | actual duration in seconds |
| sample_seconds | nominal sampling interval in seconds |
| timeline | array of observed points with Unix `ts` and integer `total` |
| history_from | Unix timestamp of first returned observation, or null |
| history_partial | boolean; indicates incomplete historical coverage |
| history_source | `minute_cache` or `hourly_archive_since_activation` |
| public_only | boolean, true |
| live | current public snapshot |
| directory | public named-directory array |
| selected_endpoint | selected filename or empty string |

A partial or empty timeline does not imply zero listeners. Use timestamps rather than assuming observations are evenly spaced. The live snapshot remains public aggregate data, even when a history endpoint is selected.

## Caching, CORS and failures

Public responses have short cache windows. The application contract uses max-age 5 seconds for endpoints/directory/history and 2 seconds for listeners. The endpoints and directory also allow 15 seconds of stale-while-revalidate; listeners allow 5 seconds. Browsers can use anonymous CORS (`Access-Control-Allow-Origin: *`); directory/history support OPTIONS preflight. Do not include credentials. Pause polling in hidden tabs and back off on failures.

Application limits are separate from Machine API policy: endpoints/listeners share 180 requests/minute per caller IP; directory has 90/minute and history 20/minute. Existing edge/runtime controls may also apply.

| HTTP | JSON error | Handling |
|---|---|---|
| 422 | invalid_public_radio_query | Remove unknown history query parameters |
| 422 | invalid_radio_range_or_endpoint | Select an allowed range/public filename |
| 429 | rate_limited | Respect Retry-After (60 seconds) |
| 503 | radio_public_unavailable | Back off and retry later |
| 503 | radio_history_unavailable | Back off and retain an unavailable/partial state |

Error bodies use `{"ok":false,"error":"..."}`. Do not cache failures or replace them with a successful zero count.

## Usage examples

```bash
curl -fsS https://api.mssv.ir/radio/endpoints
curl -fsS https://api.mssv.ir/radio/listeners
curl -fsS https://api.mssv.ir/radio/directory
curl -fsS 'https://api.mssv.ir/radio/history?range=24h'
```

The public Radio page at https://www.mssv.ir/radio-stream.html consumes the public data. Use the canonical API origin for integrations, not website-specific transport fallbacks or removed legacy paths (`/api/radio/endpoints`, `/radio-stream-listeners` on www).

These public projections never expose customer/account/service identifiers, listener IP addresses, custom domains, private service history or credentials. Public listener data does not grant access to customer-owned streaming services. Authenticated service operations remain documented separately in [service extensions](service-extensions.md).

Contract reviewed against the accepted Production history through Core 11.0.33 (2026-12-04). The four public projections were independently verified in prior releases; this documentation update does not itself constitute a new live HTTP test.
