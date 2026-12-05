# web: an HTTP client for CleverLang

HTTP/1.1 over TLS 1.3 (the `https` package, on `tls13`) or plain TCP: pooled keep-alive
connections, chunked and gzip bodies, redirects, and a request builder you chain.

```clever
import web.*
import std.{jsonObject, jsonStr}

fun main(io: Io): U8 {
  val (out, err, inp, fs, clock, rng, net, args) = io
  var http = webClient()                       // pooled, reused across sends

  val r = http.send(net, rng, clock, get("https://pkg.cleverlang.org/v1/search").query("q", "json"))
  if (r.failed()) { err.println(r.err.utf8); return 1u8 }
  val first = r.json().get("hits")?.at(0u64)?.get("name")?.asStr() ?: "?"

  val p = http.send(net, rng, clock,
    post("https://example.test/items").bearer(token).json(jsonObject().with("name", jsonStr("x"))))
  if (!p.ok()) { val d = p.describe(); err.println(d.utf8) }   // "401 not logged in"

  http.close(net)
  0u8
}
```

**Requests**: `get` `head` `post` `put` `patch` `delete` (or `request(method, url)`), then
`.header(name, value)` `.query(k, v)` `.bearer(token)` `.json(value)` `.text(s)`
`.body(bytes, contentType)` `.timeout(ms)` `.noRedirects()`. A single request can be sent
without a client: `get(url).send(net, rng, clock)`.

**Responses**: `status`, `body`, `url` (after redirects), `ok()` (2xx), `failed()` (no response;
`err` says why), `header(name)`, `text()`, `json()`, `describe()`.

**Client**: `webClient()` then `.trust(der)` (adds an anchor ahead of the built-in ones),
`.trustOnly(anchors)`, `.timeout(ms)`, `.connectTimeout(ms)`, `.userAgent(s)`, `.redirects(n)`,
`.gzip(on)`, `.idle(n)`.

The client follows up to 5 redirects, turns a 303 into a GET, and drops `Authorization` when the
host changes. A pooled connection that went stale is retried once on a new connection.

TLS comes from `tls13`, which supports ChaCha20-Poly1305 with X25519MLKEM768 or X25519, Ed25519 or
ECDSA P-256 server certificates, and one trust anchor per connection (no chain building). Each
anchor is tried in turn on `unknown_ca`. The built-in anchors are Google Trust Services WE1 and
WE2, which cover Cloudflare-fronted hosts such as pkg.cleverlang.org.

## Speed

These numbers are from an Apple Silicon Mac against a local Go server (TLS 1.3, self-signed P-256
certificate), with sequential requests. clever-web is a `--release` build.

| | clever-web | Go net/http | Bun fetch | Node fetch | curl |
|---|---|---|---|---|---|
| small GET, keep-alive, HTTP | 72 µs | 62 µs | 62 µs | 89 µs | 239 µs |
| small GET, keep-alive, HTTPS | 95 µs | 55 µs | 75 µs | 91 µs | 296 µs |
| new HTTPS connection per request | 915 µs | 681 µs | 411 µs¹ | 1391 µs | |
| new process + handshake | 7.2 ms | | | | 14.4 ms |
| 1 MiB body, HTTP | 3.2 GB/s | 4.4 GB/s | 4.0 GB/s | 2.1 GB/s | |
| 1 MiB body, HTTPS | 580 MB/s² | 1.9 GB/s | 1.6 GB/s | 1.1 GB/s | |
| chunked 1 MiB, HTTPS | 508 MB/s² | 1.7 GB/s | 1.4 GB/s | 808 MB/s | |

¹ Bun ran with certificate verification off. ² tls13 has only ChaCha20-Poly1305 in software,
while the others negotiate AES-128-GCM on the CPU's AES instructions. HTTPS bulk throughput is
bound by the cipher, not by this package.

Reproduce with `examples/bench`: `bench URL N [fresh] [ca=cert.der]`.
