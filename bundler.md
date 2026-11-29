# Bundler core

`createBundler(options)` returns a web-standard fetch handler `(Request) => Promise<Response>` implementing the server side of the [wire format](Wire-format). It is platform-pure, with no `node:` imports, so the same function serves `Bun.serve`, `Deno.serve`, service workers, edge runtimes, and (through [adapters](node)) callback servers.

```js
import {createBundler} from 'double-meh-bundler';

const bundler = createBundler({
  isUrlAcceptable: url => url.startsWith('/api/'),
  resolveUrl: url => new URL(url, 'http://api.internal:8080').href
});

Deno.serve(bundler);
```

## Options

| Option                                | Default            | Meaning                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `isUrlAcceptable(url, request, part)` | required           | **Required; the security boundary.** The constructor throws without it. `part` is the part with its body decoded: for a `QUERY` part, `body` is a `Uint8Array` of the bytes the upstream will receive, whether they arrived inline, as a string, or as base64, so one check covers every form. Decode it to check text or JSON, with `new TextDecoder('utf-8', {fatal: true})` to refuse invalid UTF-8. The body is decoded before the hook runs, so an undecodable body is a synthetic 400. An unacceptable part becomes a synthetic 403 part, and the bundle proceeds. |
| `methods`                             | `['GET']`          | The part methods served. Add `'QUERY'` to serve `QUERY` parts, which carry a body: that widens what the allow-list admits from fetching a URL to sending a body to it. Only `GET` and `QUERY` may be named; the constructor throws on anything else.                                                                                                                                                                                                                                                                                                                     |
| `resolveUrl(url)`                     | identity           | Maps public part URLs to internal ones. The result resolves against the bundler request's own URL, so relative outputs work.                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `fetch(request)`                      | `globalThis.fetch` | The upstream fetch. Inject it for tests, mocks, or in-process serving.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `maxRequests`                         | `20`               | Hard cap on parts per bundle; above it the whole request is a 400.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `partTimeout`                         | `10000`            | Per-part upstream timeout, ms. A hung upstream becomes a synthetic 504 part. The timeout is raced explicitly, so it holds even when an injected upstream ignores `AbortSignal`.                                                                                                                                                                                                                                                                                                                                                                                          |
| `streaming`                           | `true`             | Serve `+jsonl` when the request's `Accept` names it. Inert unless a client asks, and off whenever `processBundle` is set. See [Streaming](#streaming).                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `onBundleStart(context)`              | unset              | Observer: the bundle passed its guards and is about to fan out. Context: `{request, parts}`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `onItemFinish(part, context)`         | unset              | Observer: one part reached its final shape. Context: `{request, requestPart, durationMs}`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `onBundleFinish(bundle, ctx)`         | unset              | Observer: the envelope reached its final shape. Context: `{request, durationMs}` for the whole bundle.                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `processResult(part, context)`        | unset              | Transform: rewrite one finished part. Same context as `onItemFinish`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `processBundle(bundle, ctx)`          | unset              | Transform: rewrite the whole `{v: 1, parts}` envelope. Context: `{request}`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

## Hooks

Two kinds, split by whether they may change the answer.

**Observers** (`onBundleStart`, `onItemFinish`, `onBundleFinish`) are for metrics and logging. They are **not awaited**, and a throw or a rejected promise is swallowed. Instrumentation leaves behavior alone: a broken counter can't fail a bundle, and a slow logger can't delay one.

```js
const bundler = createBundler({
  isUrlAcceptable,
  onBundleStart: ({request, parts}) => metrics.count('bundle.parts', parts.length),
  onItemFinish: (part, {durationMs}) =>
    metrics.timing('bundle.part', durationMs, {status: part.status}),
  onBundleFinish: (bundle, {durationMs}) => metrics.timing('bundle', durationMs)
});
```

They fire in a fixed order per bundle: `onBundleStart`, then one `onItemFinish` per part (in fan-out completion order, not request order), then `onBundleFinish`.

The two `durationMs` values answer different questions. On `onItemFinish` it is the upstream fetch time, measured without `processResult`, so it is a clean upstream-latency signal. On `onBundleFinish` it is the whole bundle, from the protocol guards passing to the finished envelope, so it includes the fan-out and both transforms.

`onBundleStart` fires only once a bundle exists, so a 400 or 405 guard rejection doesn't fire it. `onBundleFinish` fires only once an envelope exists, so it stays silent when `processBundle` throws: **a start with no matching finish is the failure signal**, and an observer that itself throws leaves that signal intact.

**Transforms** (`processResult`, `processBundle`) are awaited and may replace what ships.

```js
const bundler = createBundler({
  isUrlAcceptable,
  processResult: (part, {requestPart}) => (part.status === 200 ? redact(part) : part),
  processBundle: bundle => ({...bundle, servedBy: process.env.HOSTNAME})
});
```

- A **nullish return keeps the original** value, by design: a dropped part would leave the client's waiter for that `id` unresolved, so a forgotten `return` degrades to a no-op instead of a hung client.
- A throwing `processResult` turns that part into a **synthetic 500**. The `id` is preserved so the waiter still resolves, and sibling parts ship normally.
- A throwing `processBundle` has no per-part isolation to fall back on: the bundle fails with a **500 problem+json**, and the consumer's error message stays server-side.
- `processResult` runs **before** the base64 sort, so a transform that turns a part binary still sorts last and preserves the compression-window locality. `processBundle` runs after the sort and owns whatever ordering it produces.

Every hook is validated at construction: supplying a non-function throws a `TypeError` naming the option, because a mistyped hook name would otherwise be ignored without a word.

## Streaming

When a client's `Accept` names `application/vnd.double-meh.bundle+jsonl`, the bundler answers with a stream instead of a document: a `{"v":1}` header line, then one part per line, each flushed as its upstream completes. The parts themselves are unchanged. For the shape and the compression trade-off (per-part flushing costs +25% bytes at 10 parts, +57% at 50), see [Wire format § Streamed framing](Wire-format#streamed-framing).

It is on by default but entirely client-driven: a client gets a stream only by asking for one.

```js
const bundler = createBundler({isUrlAcceptable}); // streaming: true is the default
```

Three things override it, and each falls back to the buffered `+json` with no error:

- **`streaming: false`**: the operator's off switch, when bytes matter more than time-to-first-part.
- **`processBundle`**: that transform needs the whole envelope, which a stream lacks. Skipping a configured transform would be worse than not streaming (it may be redacting), so the transform wins.
- **A client that doesn't name the jsonl type.** Matching is an exact essence comparison per `Accept` entry, so `+json`, a string prefix of `+jsonl`, can't opt in by accident.

Hooks behave the same either way, with one difference worth knowing: `onItemFinish` fires as each part is written to the stream, and `onBundleFinish` fires after the last line with the parts in the order they shipped.

## Behavior

- **Methods**: `PUT`, `POST`, and `QUERY`, whichever the client sends (double-meh's `io.bundle.method`, `PUT` by default); anything else → a bodyless 405 with `Allow: PUT, POST, QUERY`. This is the bundle request's own verb, separate from `methods`, which governs the parts.
- **Fan-out**: all parts run in parallel. Sub-requests are `GET`s by default. Where `methods` admits `QUERY`, a `QUERY` part's sub-request carries its decoded body, with `content-type` defaulting to `application/json` for an inline JSON body and to `text/plain;charset=UTF-8` for an inline string, the types a direct request would carry. A part whose method `methods` doesn't admit is refused synthetically, per part.
- **Headers in**: each part's whitelist (`accept`, `accept-language`, `if-none-match`, `if-modified-since`, `content-type`, case-insensitive) rides its sub-request; `authorization` and `cookie` propagate from the _outer_ request only, so they stay out of part JSON.
- **Headers out**: parts carry their cache-relevant headers (`etag`, `vary`, `cache-control`, `content-type`, …); wire-form, hop-by-hop, and `set-cookie` headers are stripped.
- **Failure granularity**: one bad upstream fails only its own part. An allow-list refusal (403), unresolvable URL or undecodable body (400), upstream failure (502), timeout (504), and a method `methods` doesn't admit (405) all become `synthetic: true` parts while siblings proceed.
- **The envelope** is `Cache-Control: no-store`: caching belongs to the parts, and the envelope is never cached as a unit.

## Exports

- `createBundler(options)`: the factory.
- `REQUEST_MIME`, `BUNDLE_MIME`, and `BUNDLE_JSONL_MIME`: the protocol content types (request, buffered response, streamed response).

See also: [Node & Express adapter](node), [Koa adapter](koa), [Wire format](Wire-format).
