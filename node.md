# Node & Express adapter

`toNodeHandler(handler, options?)` adapts the [bundler core](bundler) to the callback world: it returns a **duck-typed** `(req, res, next?)` handler, so it serves bare `node:http` and Express alike. Express's `req` and `res` are supersets of `IncomingMessage` and `ServerResponse`, and the module imports no framework.

```js
import {createServer} from 'node:http';
import {createBundler} from 'double-meh-bundler';
import {toNodeHandler} from 'double-meh-bundler/node.js';

const bundle = toNodeHandler(createBundler({isUrlAcceptable: url => url.startsWith('/api/')}));

createServer((req, res) =>
  req.url.startsWith('/bundle') ? bundle(req, res) : fallthrough(req, res)
).listen(3000);
```

Express mounts it directly:

```js
app.put('/bundle', toNodeHandler(createBundler({isUrlAcceptable})));
```

## Options

| Option     | Default | Meaning                                                                                                                                                                                                                                                                  |
| ---------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `compress` | `true`  | gzip the envelope when the client's `Accept-Encoding` allows. Bare `node:http` has no compression-middleware idiom, and the compressed envelope is the bundle's whole payoff, so the adapter owns it. Turn it off when a reverse proxy or middleware compresses for you. |

## Streamed bundles

The adapter detects a `+jsonl` response and switches its gzip to `Z_SYNC_FLUSH`, so each part reaches the client as it is written. This flush is required: with the default flush mode, gzip buffers the whole stream and the streamed bundle arrives all at once, which looks exactly like a working stream until you measure it.

The flush is what costs bytes: +25% at 10 parts, +57% at 50 (see [Wire format § The compression trade](Wire-format#the-compression-trade)). Buffered `+json` responses are untouched and keep the one-shot ratio.

## Errors

With a `next` function supplied (Express style), errors are forwarded to `next(error)`. Without one, the adapter answers 500 `application/problem+json` itself.

See also: [Koa adapter](koa), [Bundler core](bundler).
