# Wire format (v1)

The bundle protocol is deliberately **library-independent**: any client can speak it to any bundler. Detection keys on the MIME types, not on endpoints or body sniffing:

- request: `application/vnd.double-meh.bundle-request+json`
- response: `application/vnd.double-meh.bundle+json`

Both are exported as `REQUEST_MIME` / `BUNDLE_MIME`.

## Request

```json
{
  "v": 1,
  "parts": [
    {
      "id": "a",
      "url": "/api/users/42",
      "method": "GET",
      "headers": {"accept": "application/json", "if-none-match": "\"v7\""}
    }
  ]
}
```

- `id` — client-assigned, unique within the bundle; correlation is **by id, never by order**.
- `url` — the request identity; the bundler's `resolveUrl` may map it internally, but parts echo the original.
- `method` — GET only in v1 (defaults to GET; anything else is refused per part).
- `headers` — a whitelist rides per part: `accept`, `accept-language`, `if-none-match`, `if-modified-since` (case-insensitive). **Auth and cookies never appear inside parts** — the bundler propagates `authorization`/`cookie` from the outer request to every sub-request.

The bundle rides a `PUT` (or `POST`) — a bundle of GETs is idempotent, so retrying the whole envelope is safe by construction.

## Response

```json
{
  "v": 1,
  "parts": [
    {
      "id": "a",
      "url": "/api/users/42",
      "status": 200,
      "headers": {"content-type": "application/json", "etag": "\"v8\"", "vary": "Accept"},
      "body": {"name": "…"}
    },
    {"id": "b", "url": "/api/roles", "status": 304, "headers": {"etag": "\"v3\""}},
    {
      "id": "c",
      "url": "/api/broken",
      "status": 502,
      "synthetic": true,
      "headers": {"content-type": "text/plain"},
      "body": "connection refused"
    }
  ]
}
```

### Part rules

- **Parts echo their `url`** (plus optional `accept`): ids correlate waiting requests, but unclaimed parts — server-added prefetches, payloads from other endpoints — need the request identity to seed client caches.
- **Bodies by content type**: JSON types ride **inline** (that is the compression-locality payoff); `text/*` as strings; binary as base64 with `"encoding": "base64"`. 204 and 304 parts carry no body.
- **Base64 parts sort last** (stable): an incompressible span between text parts would push them out of gzip's 32KB window; text-first preserves cross-part compression.
- **Part headers** carry the cache-relevant set (`etag`, `vary`, `cache-control`, `content-type`, `last-modified`) — they drive the client's per-URL cache. Wire-form (`content-encoding`, `content-length`), hop-by-hop, and `set-cookie` headers are stripped.
- **`synthetic: true`** marks parts whose upstream transport never happened (allow-list refusal 403, unresolvable 400, non-GET 405, upstream failure 502, timeout 504). Clients map synthetic parts to their transport-failure error class; a genuine upstream non-2xx part keeps its status and body and maps to the client's normal HTTP-error path.

### Envelope rules

- The response is **`Cache-Control: no-store`**: the envelope must never be cached or revalidated as a unit — caching belongs to the parts.
- Outer-request errors are `application/problem+json`: 400 (malformed body, unknown version, too many parts), 405 + `Allow: PUT, POST`.

## Versioning

`v` is the format version. Unknown versions are refused with 400 — additive evolution happens behind new content types (a streaming `…bundle+jsonl` variant is reserved) or a new `v`.

The normative source is the design record in the [double-meh repository](https://github.com/uhop/double-meh) (`dev-docs/design.md` § bundle); the client implementation is double-meh's [bundle transport](https://github.com/uhop/double-meh/wiki/bundle).
