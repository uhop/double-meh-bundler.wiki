# double-meh-bundler ://

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/double-meh-bundler.svg
[npm-url]: https://npmjs.org/package/double-meh-bundler
[node-ci-img]: https://github.com/uhop/double-meh-bundler/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/double-meh-bundler/actions/workflows/tests.yml

`double-meh-bundler` is the server side of the [double-meh](https://github.com/uhop/double-meh) bundle protocol: it accepts one bundled request (many reads riding a single request), fans out to your services on the backend network, and returns every response in a single compressed envelope, or streams them part by part when the client asks for the [`+jsonl` framing](Wire-format#streamed-framing). The core is a web-standard **fetch handler**: it runs on `Bun.serve`, `Deno.serve`, service workers, and web-handler frameworks, and callback servers are one dependency-free adapter away.

```js
import {createBundler} from 'double-meh-bundler';

const bundler = createBundler({
  isUrlAcceptable: url => url.startsWith('/api/'), // required — the security boundary
  resolveUrl: url => new URL(url, 'http://api.internal:8080').href
});

Bun.serve({fetch: bundler});
```

## Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/double-meh-bundler)**: ranked, deep-linked search with [wiki-search](https://github.com/uhop/wiki-search). To search in place, [install the bookmarklet](https://uhop.github.io/wiki-search/). Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fdouble-meh-bundler&type=wikis).

## Why bundle

- **Compression locality**: many small JSON responses share one compression window, measured at 40–48% fewer bytes on bursts of small responses and 16–22% on medium ones.
- **Cross-origin aggregation**: one bundler origin fans out to any backend service, which HTTP/2 multiplexing can't do, since it works per origin.
- **HTTP/1.1 paths**: origins without an h2 edge also recover the classic connection-cap win.

The client keeps per-request semantics intact through bundling: per-URL caching, ETag/304 revalidation, retry, and per-request errors. For details, see double-meh's [bundle transport](https://github.com/uhop/double-meh/wiki/bundle).

## Documentation

**API**

- [Bundler core](bundler): `createBundler(options)`, the security surface, part semantics, hooks
- [Node & Express adapter](node): `toNodeHandler()`, built-in gzip
- [Koa adapter](koa): `toKoaMiddleware()`, structural typing

**Protocol**

- [Wire format](Wire-format): the v1 envelope, part rules, error mapping

**Project**

- [Release notes](Release-notes)
