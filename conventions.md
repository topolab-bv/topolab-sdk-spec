# Topolab SDK Conventions

The canonical surface every SDK implements idiomatically. The machine-readable
form is [`conventions.yaml`](conventions.yaml); each SDK lints against it.

## Construction

API key from an explicit argument or the `TOPOLAB_API_KEY` environment variable.
Auth is the `X-API-Key` header; the key is a signed JWT, so treat it as an opaque
string and never parse or trim it. `Authorization: Bearer <key>` is accepted as a
fallback on the same routes. **Data routes require an organization-scoped key** —
an organization admin creates one in the portal.

### Environments

The SDKs ship pointing at **production** (`https://api.topolab.nl`). Select
staging with the `environment` option (`"production"` | `"staging"`); an explicit
`base_url` overrides it (self-hosting / tests). Resolution precedence,
most-specific first:

1. `base_url` argument
2. `environment` argument
3. `TOPOLAB_BASE_URL` env var
4. `TOPOLAB_ENV` env var (`production` | `staging`)
5. production default

| Environment | Base URL |
|---|---|
| `production` (default) | `https://api.topolab.nl` |
| `staging` | `https://api.topolab.dev` |

```python
Client(api_key="…", environment="staging")          # Python
```
```ts
new Client({ apiKey: "…", environment: "staging" })  // TypeScript
```
```r
tl_client(api_key = "…", environment = "staging")    # R
```
```go
topolab.New(topolab.WithAPIKey("…"), topolab.WithEnvironment("staging")) // Go
```

## Methods

| Op | Python (sync; async mirrors with `await`) | TypeScript | R | Go |
|---|---|---|---|---|
| client | `Client(api_key=)` / `AsyncClient(api_key=)` | `new Client({apiKey})` | `tl_client(api_key=)` | `topolab.New(WithAPIKey(…))` |
| handle | `tl.dataset("slug")` | `tl.dataset("slug")` | `tl_dataset(tl, "slug")` | `tl.Dataset("slug")` |
| catalog | `tl.datasets.list(...)` | `tl.datasets.list({...})` | `tl_datasets(tl, ...)` | `tl.Datasets.List(ctx, …)` |
| metadata | `ds.metadata()` | `ds.metadata()` | `tl_metadata(ds)` | `ds.Metadata(ctx, locale)` |
| sample | `ds.sample(format=)` | `ds.sample({format})` | `tl_sample(ds, format=)` | `ds.Sample(ctx, format)` |
| bulk geojson | `ds.to_geojson()` | `ds.toGeoJSON()` | `tl_geojson(ds)` | `ds.ToGeoJSON(ctx)` |
| download | `ds.download(path, format=)` | `download(ds, path, {format})` (`@topolab/sdk/node`) | `tl_download(ds, path, format=)` | `ds.Download(ctx, path, format)` |
| geo convert | `ds.to_geodataframe()` (`[geo]`) | — (returns typed GeoJSON) | `as_sf(ds)` | — (returns typed GeoJSON) |
| spatial | `ds.items(bbox=, limit=, **filters)` | `ds.items({bbox,limit,...})` | `tl_items(ds, bbox=, ...)` | `ds.Items(ctx, &ItemsOptions{…})` |
| paginate | `ds.iter_items(page_size=, total_limit=)` | `ds.iterItems({...})` | `tl_items_all(ds, ...)` | `ds.IterItems(ctx, …)` / `ds.ItemsAll(ctx, …)` |
| **owned** | `tl.datasets.owned(limit=, offset=)` | `tl.datasets.owned({limit,offset})` | `tl_datasets_owned(tl, ...)` | `tl.Datasets.Owned(ctx, …)` |
| **owned (all)** | `tl.datasets.iter_owned()` | `tl.datasets.iterOwned()` | `tl_datasets_owned_all(tl)` | `tl.Datasets.IterOwned(ctx, …)` |
| **archives** | `ds.archives()` | `ds.archives()` | `tl_archives(ds)` | `ds.Archives(ctx)` |
| **archive** | `ds.archive(path, month=, format=)` | `downloadArchive(ds, path, {month,format})` | `tl_archive(ds, path, month=, format=)` | `ds.Archive(ctx, path, month, format)` |
| **coordinates** | `ds.coordinates(limit=, offset=)` | `ds.coordinates({limit,offset})` | `tl_coordinates(ds, ...)` | `ds.Coordinates(ctx, …)` |
| **sql** | `tl.sql(query, max_rows=)` | `tl.sql(query, {maxRows})` | `tl_sql(tl, query, max_rows=)` | `tl.SQL(ctx, query, …)` |

Formats — **sample:** `csv, json, geojson, kml`. **bulk / archive:** `csv, json, geojson, kml, shp`.
Spatial params: `bbox` `[minLon,minLat,maxLon,maxLat]` (sent as a comma string on
the wire), `limit` (1–1000, default 100), `offset`, filters `category`/`city`/`country`.

## Slug → OGC collection resolution

**The OGC `collectionId` is the dataset slug.** `GET /v1/ogc/collections` emits
slugs, so a handle addresses its collection directly and no metadata round-trip
is needed. The legacy `dataset-{UUID}` form still resolves server-side for old
clients, but SDKs must not construct it.

## Errors

Every error shares one envelope, produced by the engine's global exception filter:

```json
{ "code": 403, "message": "This endpoint requires the api-access add-on",
  "path": "/v1/dataset/{table}/files/geojson", "method": "GET",
  "time": "2026-09-08T23:42:15.819Z", "requestId": "25c2a6a1…" }
```

```json
{ "code": "SPENDING_LIMIT_EXCEEDED",
  "message": "Organization monthly spending limit exceeded",
  "details": { "limit": 5000, "consumed": 4995, "remaining": 5,
               "periodEnd": "2026-11-30T23:59:59.999Z" },
  "path": "/v1/dataset/{table}/files/geojson", "method": "GET",
  "time": "2026-11-07T11:52:28.000Z", "requestId": "8f0c41d2…" }
```

- **There is no `statusCode` field.**
- **`code` is a string or a number.** When the engine throws a named code it is
  that string, always upper-snake (`^[A-Z][A-Z0-9_]{0,63}$`), such as
  `SPENDING_LIMIT_EXCEEDED`. Otherwise it is the numeric HTTP status. `code`
  therefore no longer always equals the HTTP status, and SDKs type it as
  string-or-number.
- **`details`** is present only for the codes and statuses listed below, and
  carries only allow-listed, typed keys. Anything else the server knows stays
  server-side.
- `requestId` is also returned as the `X-Request-Id` header.

SDKs choose the error class from the **HTTP status**, never from a body field, so
the classes below are unchanged. `code` refines the meaning inside a class: a 403
with `SPENDING_LIMIT_EXCEEDED` is still an `AccessDeniedError`.

### Fields on every SDK error

| Field | Python | TypeScript | R | Go |
|---|---|---|---|---|
| HTTP status (always a number) | `.status` (`.status_code` kept) | `.status` (`.statusCode` kept) | `$status` | `.StatusCode` |
| Envelope `code` | `.code`: `str \| int \| None` | `.code`: `string \| number \| undefined` | `$code`: character or integer | `.Code`: `topolab.Code` |
| `details` | `.details`: `dict \| None` | `.details`: `Record<string, unknown> \| undefined` | `$details`: list or `NULL` | `.Details`: `map[string]any` (nil when absent) |
| Request id | `.request_id` | `.requestId` | `$request_id` | `.RequestID` |

- `status` comes from the HTTP response. Callers that relied on `code` being the
  status must read `status` instead.
- When the body carries no usable `code` (for example a proxy's HTML error page),
  `code` falls back to the HTTP status.
- Errors raised before a response exists (network failures, client-side
  validation) have no status, code or details.
- Compare string codes by equality (`err.code == "SPENDING_LIMIT_EXCEEDED"`). Never
  compare `code` with a number to learn the status.

### Known string codes

Codes the SDK surface (datasets, OGC, archives, coordinates, SQL) can return:

| Status | Code | Meaning | `details` |
|---|---|---|---|
| 403 | `SPENDING_LIMIT_EXCEEDED` | A metered call (download, SQL) would pass the organization's monthly spending limit. Surfaces as `AccessDeniedError`. | `limit`, `consumed`, `remaining` (numbers), `periodEnd` (ISO 8601 timestamp) |
| 400 | `SQL_DATA_ERROR` | The SQL query raised a data error while evaluating a value, such as a bad cast. The message names the SQLSTATE. | none |
| 400 | `MAX_NODES_EXCEEDED`, `MAX_DEPTH_EXCEEDED`, `MAX_ARRAY_LENGTH_EXCEEDED`, `MAX_KEYS_EXCEEDED` | A JSON request body is larger or deeper than the server accepts. | none |
| 400 | `PROTOTYPE_POLLUTION_KEY` | A JSON request body contains a forbidden key (`__proto__`, `constructor`, `prototype`). | none |
| 429 | `RATE_LIMIT_EXCEEDED` | The API key passed its per-minute rate limit (see [Rate limits](#rate-limits)). The response also carries `Retry-After`. Surfaces as `RateLimitError`. | `retryAfter` (seconds), `limit`, `remaining` (numbers), `resetAt` (ISO 8601 timestamp) |
| 429 | `USAGE_QUOTA_EXCEEDED` | The API key has used up its usage quota. Waiting does not help, so there is no `retryAfter` and no `Retry-After`. Surfaces as `RateLimitError`. | `quota`, `used` (numbers) |
| 503 | `FILE_PREPARING` | The file is being built. The old download routes send it with `Retry-After` (at most 20 seconds) and the SDKs retry it like any 503. The SDKs also raise it themselves, with status 202, when the link route still answers "preparing" after their 30-minute wait (see [Downloading files](#downloading-files)). Surfaces as `ServerError`. | `retryAfter` (seconds), `linkRoute` (path); from an SDK's own wait: `retryAfter`, `build` |
| 503 | `FILE_BUILD_FAILED` | The file could not be built. Sent with `Retry-After`; retried like any 503, then raised. Surfaces as `ServerError`. | `retryAfter`, `linkRoute` |
| 413 | `FILE_TOO_LARGE` | The file is over the old current-month route's 500 MB limit; the link route serves it. Surfaces as `ValidationError`. | `linkRoute` (path) |
| 400 | `SQL_FUNCTION_NOT_ALLOWED` | The SQL query calls a function the proxy does not allow (`set_config`, `current_setting`, `pg_sleep` and its variants). Surfaces as `ValidationError`. | none |
| 400 | `QUERY_TOO_EXPENSIVE` | The SQL query's estimated cost is above the server's limit, or it ran out of the memory or temporary disk a query may use. Surfaces as `ValidationError`. | none |
| 503 | `BUSY` | All SQL query slots are in use. The top-level `reason` is `ORGANIZATION_LIMIT` (your organization already runs as many SQL queries at once as one organization may), `FLEET_LIMIT` (every slot on the platform is in use) or `SLOT_STORE_UNAVAILABLE` (the slots cannot be checked right now). The response carries `Retry-After`. Surfaces as `ServerError`. | `retryAfter` (seconds) |
| 401 | `API_KEY_REQUIRED`, `AUTH_REQUIRED`, `INVALID_API_KEY`, `INVALID_SESSION` | No API key, no key or session, an invalid key, or an invalid session. Surfaces as `AuthenticationError`. | none |
| 401 | `API_KEY_PERMISSION_DENIED`, `API_KEY_RESOURCE_DENIED` | The key's permissions or resources do not cover the call. | none |
| 401 | `API_KEY_REVOKED` | The API key has been revoked. Surfaces as `AuthenticationError`. | none |
| 401 | `INVALID_TOKEN`, `SESSION_EXPIRED`, `SESSION_REVOKED`, `ACCOUNT_NOT_PERMITTED` | Session (browser) authentication: a malformed or wrongly signed token, an expired or revoked session, or an account that no longer exists or is blocked. An SDK using an API key does not meet these. | none |
| 401 | `MCP_STAFF_ONLY` | The MCP endpoint is limited to Topolab staff. | none |
| 401 | `IP_ADDRESS_UNVERIFIED`, `IP_NOT_ALLOWED` | The caller's IP address could not be read, or is not on the key's allowlist. | none |
| 403 | `ORG_IP_NOT_ALLOWED` | The IP address is not on the organization's API allowlist. | none |
| 403 | `ORG_SCOPED_KEY_REQUIRED`, `ORGANIZATION_REQUIRED`, `NOT_ORGANIZATION_MEMBER`, `PERMISSION_REQUIRED` | The call needs an organization-scoped key, an organization, membership, or an organization permission the caller lacks. | none |
| 403 | `ROLE_REQUIRED` | The caller lacks an organization role the call needs. | none |
| 403 | `CSRF_ORIGIN_MISSING`, `CSRF_ORIGIN_NOT_ALLOWED` | A state-changing browser request without an allowed Origin or Referer; not met by API-key calls. | none |
| 403 | `DATASET_ACCESS_DENIED` | The organization has no access to the dataset. A dataset that does not exist gets the same answer. | none |
| 403 | `DATASET_NOT_SPECIFIED`, `ENDPOINT_MISCONFIGURED`, `BUILD_NOT_PREPARING` | The dataset could not be determined, the route cannot be authorized per dataset, or the file build is no longer being prepared (ask again). | none |
| 404 | `DATASET_NOT_FOUND`, `COLLECTION_NOT_FOUND`, `FEATURE_NOT_FOUND`, `BUILD_NOT_FOUND` | The dataset, OGC collection, OGC feature or file build does not exist. | none |
| 403 | `LINK_WRONG_CALLER`, `LINK_NOT_CHARGED` | A download link was issued to the other kind of caller (API key vs session), or was never charged. Surfaces as `AccessDeniedError`. | none |
| 404 | `LINK_NOT_FOUND` | The download link's token is unknown or belongs to another organization. Surfaces as `NotFoundError`. | none |
| 410 | `LINK_EXPIRED` | The download link is older than 10 minutes; ask for a new one. | none |
| 404 | `FILE_NOT_AVAILABLE`, `ARCHIVE_NOT_AVAILABLE`, `COLUMNS_NOT_AVAILABLE`, `NOTICES_NOT_AVAILABLE`, `SAMPLE_NOT_AVAILABLE`, `DOCUMENT_NOT_FOUND` | The file, archive, column list, notices, sample or document is not available. | none |
| 404 | `MONTH_OUTSIDE_RETENTION`, `RELEASE_NOT_FOUND` | The month is outside the plan's retention window, or the dataset has no live release for it. | none |
| 400 | `INVALID_RELEASE_MONTH` | `releaseMonth` is not a `YYYY-MM` month. | none |
| 429 | `DAILY_DOWNLOAD_LIMIT_REACHED` | The portal's daily download limit for the dataset is used up. | none |

Codes from other parts of the API, listed so a shared error handler recognises them:

| Status | Code | Meaning | `details` |
|---|---|---|---|
| 403 | `ADVANCED_REQUIRED` | Data Studio: a pipeline or generated file needs Advanced columns the organization does not hold. The body also carries `legacyCode: "HIGH_VALUE_DATA_REQUIRED"`, the code it had before the rename; the engine drops `legacyCode` in a later release. Test `code` first; accept `HIGH_VALUE_DATA_REQUIRED` in `code` or `legacyCode` only as a fallback. Surfaces as `AddonRequiredError` with the add-on `advanced`. | `columns`, `datasetIds` (lists of identifiers) |
| 403 | `ADDON_REQUIRED` | The API key's organization lacks an add-on the route needs. The message is unchanged (`This endpoint requires the <addon> add-on`). Surfaces as `AddonRequiredError`. | `addon` (the add-on, e.g. `api_access`) |
| 410 | `REGENERATE_REQUIRED` | Data Studio: the file predates build tracking; run the pipeline again. | none |
| 400 | `METADATA_NOT_READABLE` | Data Studio: a pipeline cannot read the metadata column; select named columns. | none |
| 403 | `SSO_REQUIRED` | Sign-in: the organization enforces single sign-on, so no magic link is sent. | none |
| 503 | `SSO_CHECK_UNAVAILABLE` | Sign-in: the single sign-on lookup failed; try again. | none |
| 400 | `CONFIGURATION_VALIDATION_FAILED`, `UNSUPPORTED_ADDON_SUBTYPE`, `INVALID_TRIGGER_CODE`, `INVALID_DESTINATION_TARGET`, `DESTINATION_HAS_NO_SECRET` | Order add-on and delivery-destination configuration was rejected. | none |
| 404 | `ORG_DESTINATION_NOT_FOUND` | The delivery destination does not exist. | none |

Numeric codes that carry `details`:

| `code` | Meaning | `details` |
|---|---|---|
| `402` | Not enough credits for the call (`InsufficientCreditsError`). | `required`, `available` |
| `413` | A Data Studio upload exceeds the storage quota. | `quotaBytes`, `usageBytes`, `additionalBytes` |

The chat API streams answers as Server-Sent Events and reports a failed turn as an
`error` event, `{type: "error", code, message}`, not as an HTTP error envelope.
Its codes are upper-snake, like the envelope's: `PROVIDER_DOWN`, `RATE_LIMITED`,
`AUTH_REQUIRED`, `INTERNAL`, `NOT_ENTITLED`, `CREDITS_EXHAUSTED`,
`DAILY_LIMIT_REACHED`, `BUDGET_EXHAUSTED`, `INVALID_REQUEST`, `AI_BUSY`,
`AI_INTERRUPTED` and `AI_CANCELLED`. The AI metering refusals are `AI_BUSY`
(another AI request for the organization is still running; try again shortly),
`AI_INTERRUPTED` (the answer was interrupted and not charged; ask again) and
`AI_CANCELLED` (the request was cancelled and not charged). Data Studio's HTTP
errors send the same codes in the envelope: `CREDITS_EXHAUSTED` (402),
`NOT_ENTITLED` (403), `AI_BUSY` (409), `AI_INTERRUPTED` (503) and `AI_CANCELLED`
(499). The SDKs do not call the chat API.

### Recognising an add-on requirement

Key on the envelope's `code`, never on message prose, wherever the API sends one:

| `code` | Add-on |
|---|---|
| `ADDON_REQUIRED` | `details.addon`, normalised to a slug (lower-case; spaces and underscores become hyphens, so `api_access` is `api-access`) |
| `ADVANCED_REQUIRED` (or the old `HIGH_VALUE_DATA_REQUIRED`, in `code` or in `legacyCode`) | `advanced` |

The Advanced tier has one name, `advanced`. The old slug `high-value-data` is
accepted only as an input alias (an SDK argument that names a tier); an SDK
never reports it. Which columns are Advanced comes from the API (the dataset's
schema and columns routes), never from a list in an SDK.

Older servers refuse a missing add-on with a plain 403 whose `code` is the number
403, so for those the message is the only signal. This fallback applies to every
403 that is neither `ADVANCED_REQUIRED` nor `ADDON_REQUIRED`, and goes when the
server always sends the code; two message shapes carry it, and a
403 that matches neither is an access denial:

| Message | Add-on |
|---|---|
| `This endpoint requires the api-access add-on` | `api-access` |
| `Archive access requires the Archived Data add-on. Please upgrade to access historical data.` | `archived-data` |

Add-on identifiers are **hyphenated slugs** (`api-access`, `gis-access`,
`archived-data`, `advanced`, `sql-access`). Match with
`requires the (.+?) add-?on` (case-insensitive) and normalise the capture by
lower-casing it and replacing spaces with hyphens, so both shapes yield the same
slug; a captured `high-value-data` becomes `advanced`. A `\w+` capture does
**not** work: it stops at the hyphen and matches nothing.

| Trigger | Error | Notes |
|---|---|---|
| 401 | `AuthenticationError` | missing/invalid/revoked key |
| 403 + `ADVANCED_REQUIRED`, or 403 + addon message | `AddonRequiredError` | `.addon` is the normalised slug (`advanced`, `api-access`, `archived-data`, …) |
| 403 (access) on data route | `AccessDeniedError` | unknown **or** unauthorized slug |
| 402 | `InsufficientCreditsError` | body `{required, available}` |
| 404 (metadata route) | `NotFoundError` | unknown slug on `GET /v1/dataset/:table` |
| 400 (non-org key on OGC) | `ConfigurationError` | key not organization-scoped |
| 408 | `QueryTimeoutError` | SQL exceeded the server's time limit (statement timeout or the run's time budget) |
| 429 | `RateLimitError` | carries `retry_after`: the `Retry-After` header, else `details.retryAfter`, else a top-level `retryAfter` from older engines; auto-retried |
| other 4xx | `ValidationError` | bad params |
| 5xx | `ServerError` | retried |
| network | `ConnectionError` | transport failure |

## Rate limits

Each API key has its own per-minute request limit, set by the organization's
plan:

| Plan | Requests per minute, per key |
|---|---|
| Free | 60 |
| Team | 300 |
| Enterprise | 1,000 |

Every response to an API-key request reports the key's window in these headers:

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit-ApiKey` | Requests allowed per minute for this key |
| `X-RateLimit-Remaining-ApiKey` | Requests left in the current window |
| `X-RateLimit-Reset-ApiKey` | Seconds until the window resets |

A key with a usage quota also gets `X-Quota-Limit`, `X-Quota-Used` and
`X-Quota-Remaining`. The unsuffixed `X-RateLimit-*` headers (and their
`-short`, `-medium` and `-long` variants) belong to the service-wide throttler,
not to the key.

Passing the key's limit answers **429** with the `RATE_LIMIT_EXCEEDED` code and a
`Retry-After` header (whole seconds, rounded up):

```json
{ "code": "RATE_LIMIT_EXCEEDED", "message": "Rate limit exceeded",
  "details": { "retryAfter": 42, "limit": 300, "remaining": 0,
               "resetAt": "2026-11-07T12:01:00.000Z" },
  "path": "/v1/dataset/{table}/files/geojson", "method": "GET",
  "time": "2026-11-07T12:00:18.000Z", "requestId": "4d6f8a0c…" }
```

Using up the key's usage quota answers **429** with `USAGE_QUOTA_EXCEEDED` and
`details: {quota, used}`, and no wait, because waiting does not help.

SDKs retry a 429 after the server's wait, read in this order:

1. the `Retry-After` header (delay-seconds, or an HTTP date per RFC 9110);
2. `details.retryAfter` (seconds);
3. a top-level `retryAfter` (engines older than the `RATE_LIMIT_EXCEEDED` code).

With none of these they fall back to exponential backoff. `RateLimitError`
exposes the same value as its retry-after field.

## Pulling data you own

The integration loop these SDKs are built for — discover what the organization
licences, then pull each dataset's newest snapshot — needs no hard-coded slugs:

```python
for ds in tl.datasets.iter_owned():
    tl.dataset(ds.table).archive(f"{ds.table}.zip", month="latest", format="geojson")
```

`owned()` is authoritative: it is filtered by the same licence check the download
routes enforce, so everything it returns is downloadable. Each entry also carries
absolute `links`, letting an integration follow URLs instead of building paths.

### Addressing an archive

`month` accepts three forms:

| Value | Meaning |
|---|---|
| `latest` | Newest archive inside your plan's retention window |
| `YYYY-MM` | That month |
| `YYYY-MM-DD` | The month containing that date |

A malformed or impossible month (`2026-13`, `2026-07-99`) is a **400**. A real
month with no archive available is a **404** — as are months outside your
retention window and months that have not started, which are deliberately
indistinguishable so the response never reveals an archive you cannot access.

### Retention

Team plans see a trailing 12 months of archives; Enterprise and full-history
add-ons see everything. `archives()` already reflects your window, so it never
lists a month that would 404.

## Coordinate rows

`GET /v1/dataset/{table}/coordinates` answers with a bare JSON array, ordered by
`id`, and puts the paging facts in the `X-Total-Count`, `X-Returned-Count` and
`X-Offset` headers. Each element is one record as a **flat row**:

| Position | Key | Type |
|---|---|---|
| first | `id` | string (UUID) |
| directly after `location_name` (after `id` when the dataset has no `location_name`) | `latitude`, `longitude` | number or null (WGS 84) |
| between | the dataset's columns for your tier, in the dataset's column order | per column |
| after the dataset's columns | `geo_type` | string or null; `POINT` on this route |
| last | `geometry` | GeoJSON Point, `coordinates` in `[longitude, latitude]` order |

- The row is the free sample's row (`/v1/dataset/{table}/sample/json`) for the
  same tier and record, plus `id`. `GET /v1/dataset/{table}` describes the
  columns in `columns` (name, label, type, tier).
- An empty value is `null`, never `""`. A list (`tags`, `category_path`,
  `services`) is a JSON array.
- The advanced columns (such as `phone`, `email`, `website`, `hours` and
  `services`) and their credit columns are present only when your organization
  has Advanced columns for the dataset. A credit column must be shown
  wherever the values it credits are shown.
- A column the dataset keeps private is absent.
- The route serves each record's point, so a line or an area arrives as its
  representative point. The files carry the full shapes.

`conventions.yaml` (`coordinate_row`) holds the same rules in machine-readable
form, and `fixtures/owned/coordinates.json` is a page of two rows.

Every SDK types the fixed keys and keeps the dataset's columns as they arrive,
in the order the API sent them:

| | Python | TypeScript | R | Go |
|---|---|---|---|---|
| fixed keys | `row.id`, `row.latitude`, `row.longitude` (`float` or `None`), `row.geo_type`, `row.geometry` | `row.id`, `row.latitude`, `row.longitude` (`number` or `null`), `row.geo_type`, `row.geometry` | `row$id`, `row$latitude`, `row$longitude` (numeric or `NULL`), `row$geo_type`, `row$geometry` | `row.ID`, `row.Latitude`, `row.Longitude` (`*float64`), `row.GeoType`, `row.Geometry` |
| a dataset column | `row.city`, `row.model_extra["city"]` | `row.city` (`unknown`) | `row$city` | `row.Columns["city"]` |
| every key in order | `row.model_dump()` | `Object.keys(row)` | `names(row)` | `row.Keys`, `row.Value(key)` |

### Moving from the nested row

The earlier row nested its columns in a `metadata` object and sent `latitude`
and `longitude` as decimal text. A client of that shape changes:

| Nested row | Flat row |
|---|---|
| `row.metadata.city` | `row.city` |
| `row.latitude == "51.49638600"` (text) | `row.latitude == 51.496386` (number) |
| `row.location` (GeoJSON) | `row.geometry` (GeoJSON Point) |
| `metadata.geo_type`, the stored type (such as `ST_Point`) | `geo_type`, the served type in upper case (`POINT`) |
| `metadata.modules` | flat statistical code columns (`nuts3`, `municipality_code`, ...) |
| `datasetId` | dropped (the slug you called is the dataset) |

### Downloading files

`download()` and `archive()` fetch files through the link route,
`POST /v1/dataset/{table}/exports`:

| Call | Body |
|---|---|
| `download(path, format)` | `{"format": …, "bundle": "file"}`: the current month's file as it is |
| `archive(path, month, format)` | `{"format": …, "month": …, "bundle": "zip"}`: that month's zip |

- **200** names a download link (`url`), valid for 10 minutes. It is an
  absolute URL on the API itself (`/v1/dataset/{table}/exports/file?...&lid=<token>`),
  not a signed storage URL, and it needs the **same credentials as the request
  that issued it**: send the client's `X-API-Key`. Send the key **only when the
  link's origin (scheme, host and port) equals the client's configured base URL
  origin**; a link to any other host gets no key (and, in JavaScript, no
  `Accept`). Follow redirects by hand and apply the rule to every hop, with a
  sticky flag: once a hop has gone to another origin, no later hop carries the
  key, even one that comes back to the API origin. Send the link's query string
  (including `lid`) unchanged. Responses carry `Cache-Control: no-store` and
  support a single `Range` header (206, or 416 when unsatisfiable). The AI/MCP
  one-time download link is a different link and needs no credentials.
- **The documents.** A 200 also names the build's documents in `documents`:
  a signed link to its `columns.json` (`documents.columns`, or null) and one
  per notice file (`documents.notices`, each `{name, url}`). `download()`
  writes them beside the file, fetched with the same key rule as the file (document links are
  `/v1/dataset/{table}/exports/documents/{name}?tier=&month=`):
  `columns.json` as `<file>.columns.json`, and each notice as
  `<file>.notices/<name>`. A notice whose name is not a plain file name
  (`^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$`) is skipped. A document that cannot be
  fetched fails the call: the notices carry the licences and attributions the
  data needs. `archive()` writes the zip only: it holds the documents itself.
- **202** means the file is being prepared. Wait `retryAfterSeconds` (the
  `Retry-After` header when the body has none; 5 seconds when neither is set;
  at least 1 second) and post again. Waiting costs no credits. Stop after 30
  minutes with `FILE_PREPARING` and the build id in `details.build`; the build
  keeps going on the server.
- **404 or 405** means the server has no link route (every server before the
  route ships, and again after a rollback). Make the old call instead, on this
  call only: `GET /v1/dataset/{table}/files/{format}` for `download()`,
  `GET /v1/dataset/{table}/archives/{month}/{format}` for `archive()`, with
  today's behaviour and retries. Never remember the outcome between calls.
- **Every other error** is raised as usual, never a fallback: 402, 403, 5xx
  (including `FILE_BUILD_FAILED`) and 400.
- An error from a link on the API origin is raised as any API error, with its
  `code`: 403 `LINK_WRONG_CALLER` (the link was issued to an API-key caller and
  is used by a session, or the reverse), 403 `LINK_NOT_CHARGED` (the link was
  never charged), 404 `LINK_NOT_FOUND` (unknown token, or another
  organization's), 410 `LINK_EXPIRED` (older than 10 minutes). Ask the link
  route again for a new link. An error from any other host is raised with the
  class of its status and a message of the SDK's own; that host's body is not
  repeated, since it can quote a signature.
- The link's query is its signature: a working link to the file for 10
  minutes. It never goes into a log line or an error. A refused connection or a
  timeout on a link names the scheme, host and path only, and the
  SDK's own request logging (httpx's request line in Python) leaves the query
  out while the request still sends it.

`sample()` and `to_geojson()` keep their routes.

## SQL access

`tl.sql(...)` requires the `sql-access` entitlement, which is part of the
Enterprise plan and is not sold separately. Queries run read-only against the
datasets you licence: a single `SELECT` (or `WITH`), no DDL/DML, no system
catalogues, and every relation the planner resolves must be a dataset your
organization holds an active licence for.
