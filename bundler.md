# Bundler core

`createBundler(options)` returns a web-standard fetch handler `(Request) => Promise<Response>` implementing the server side of the [wire format](Wire-format). Platform-pure — no `node:` imports — so the same function serves `Bun.serve`, `Deno.serve`, service workers, edge runtimes, and (through [adapters](node)) callback servers.

```js
import {createBundler} from 'double-meh-bundler';

const bundler = createBundler({
  isUrlAcceptable: url => url.startsWith('/api/'),
  resolveUrl: url => new URL(url, 'http://api.internal:8080').href
});

Deno.serve(bundler);
```

## Options

| Option                          | Default            | Meaning                                                                                                                                                                         |
| ------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `isUrlAcceptable(url, request)` | —                  | **Required; the security boundary.** The constructor throws without it. An unacceptable part becomes a synthetic 403 part — the bundle proceeds.                                |
| `resolveUrl(url)`               | identity           | Maps public part URLs to internal ones. The result resolves against the bundler request's own URL, so relative outputs work.                                                    |
| `fetch(request)`                | `globalThis.fetch` | The upstream fetch — inject it for tests, mocks, or in-process serving.                                                                                                         |
| `maxRequests`                   | `20`               | Hard cap on parts per bundle; above it the whole request is a 400.                                                                                                              |
| `partTimeout`                   | `10000`            | Per-part upstream timeout, ms. A hung upstream becomes a synthetic 504 part. The timeout is raced explicitly, so it holds even when an injected upstream ignores `AbortSignal`. |

## Behavior

- **Methods**: `PUT` and `POST`; anything else → 405 with `Allow: PUT, POST`.
- **Fan-out**: all parts run in parallel; sub-requests are GET-only (a non-GET part is refused synthetically, per part).
- **Headers in**: each part's whitelist (`accept`, `accept-language`, `if-none-match`, `if-modified-since`, case-insensitive) rides its sub-request; `authorization` and `cookie` propagate from the _outer_ request only — they never appear inside part JSON.
- **Headers out**: parts carry their cache-relevant headers (`etag`, `vary`, `cache-control`, `content-type`, …); wire-form, hop-by-hop, and `set-cookie` headers are stripped.
- **Failure granularity**: one bad upstream never fails the bundle — allow-list refusal (403), unresolvable URL (400), upstream failure (502), timeout (504), and non-GET (405) all become `synthetic: true` parts while siblings proceed.
- **The envelope** is `Cache-Control: no-store`: caching belongs to the parts, never to the envelope as a unit.

## Exports

- `createBundler(options)` — the factory.
- `REQUEST_MIME` / `BUNDLE_MIME` — the two protocol content types.

See also: [Node & Express adapter](node), [Koa adapter](koa), [Wire format](Wire-format).
