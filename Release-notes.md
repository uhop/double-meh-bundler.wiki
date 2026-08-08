# Release notes

## 1.0.0 (unreleased)

The initial release.

- `createBundler(options)` — the web-standard fetch-handler core (platform-pure: Bun/Deno/service workers/edge): v1 wire format, required `isUrlAcceptable` allow-list, `resolveUrl` mapping, outer-request auth/cookie propagation, per-part conditional headers, parallel fan-out, per-part failure granularity (synthetic 403/400/405/502/504 parts), `partTimeout` raced explicitly against signal-ignoring upstreams, base64-sorts-last envelope assembly, `Cache-Control: no-store` envelopes.
- Hooks — observers `onBundleStart` / `onItemFinish` / `onBundleFinish` (unawaited, failures swallowed: instrumentation cannot fail a bundle; per-part `durationMs` is upstream time, whole-bundle `durationMs` covers fan-out and transforms) and transforms `processResult` / `processBundle` (awaited; nullish keeps the original, a throw degrades to a synthetic 500 part or a 500 envelope). `processResult` runs before the base64 sort so transformed binary parts still sort last.
- `double-meh-bundler/node.js` — duck-typed `(req, res, next?)` adapter covering bare `node:http` and Express; gzips the envelope by default.
- `double-meh-bundler/koa.js` — duck-typed terminal Koa middleware with structural types (no `@types/koa`); works around Koa's null-body → 204 rewrite.
- Conformance-tested against real `node:http` and real Koa servers on Node, Bun, and Deno, and cross-tested against the double-meh client over real HTTP.
