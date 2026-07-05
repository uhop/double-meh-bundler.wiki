# Release notes

## 1.0.0 (unreleased)

The initial release.

- `createBundler(options)` — the web-standard fetch-handler core (platform-pure: Bun/Deno/service workers/edge): v1 wire format, required `isUrlAcceptable` allow-list, `resolveUrl` mapping, outer-request auth/cookie propagation, per-part conditional headers, parallel fan-out, per-part failure granularity (synthetic 403/400/405/502/504 parts), `partTimeout` raced explicitly against signal-ignoring upstreams, base64-sorts-last envelope assembly, `Cache-Control: no-store` envelopes.
- `double-meh-bundler/node.js` — duck-typed `(req, res, next?)` adapter covering bare `node:http` and Express; gzips the envelope by default.
- `double-meh-bundler/koa.js` — duck-typed terminal Koa middleware with structural types (no `@types/koa`); works around Koa's null-body → 204 rewrite.
- Conformance-tested against real `node:http` and real Koa servers on Node, Bun, and Deno, and cross-tested against the double-meh client over real HTTP.
