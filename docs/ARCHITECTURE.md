# Architecture

TeraBox WebDAV Worker is a single Cloudflare Worker that speaks two protocols to the same TeraBox account:

- **WebDAV** (RFC 4918) for rclone, davfs2, GNOME Files, Finder, Explorer, and other clients.
- **A browser page** for people who just want to sign in, browse, and upload files without configuring a client.

It has no server of its own. Files stay in TeraBox; the Worker holds only a Durable Object for WebDAV lock records and dead properties.

```text
TeraBox account  ←→  Cloudflare Worker  ←→  WebDAV clients / browser
                     ├─ auth (Basic or per-tab page session)
                     ├─ WebDAV surface (RFC 4918)
                     ├─ browser viewer + chunked uploader
                     ├─ TeraBox API client (private web API)
                     └─ Durable Object: locks + dead properties
```

## Request flow

1. **Configuration check.** The Worker parses `USERS` and checks `COOKIE`. Missing or malformed configuration returns `500 WebDAV server not configured` for everyone (fail closed).
2. **Authentication.** WebDAV clients send HTTP Basic auth on every request. A browser page navigation without credentials gets the static viewer shell; its sign-in card posts to `/.dav-login`, keeps the Basic credential in `sessionStorage` for that tab, and every listing/action still authenticates on the server. A `?ot=` signed link lets the page open or download a file for 60 seconds without exposing the password.
3. **Surface selection.** WebDAV methods go to the RFC 4918 handler. A browser `GET` that accepts HTML gets the viewer; an unauthenticated request without browser headers gets a `401` with `WWW-Authenticate`.
4. **TeraBox calls.** `TeraboxClient` talks to TeraBox's private web API using the session cookie. The jsToken is scraped from the origin page at runtime and cached for 5 minutes, minted from the Worker's own egress IP so the token and session share a network path. `sign.ts` handles the download signature, chunk sizing, and cookie normalisation.
5. **Pacing and state.** Every outbound call is paced by `MIN_GAP_MS` (default 400 ms), account-wide, serialized through the `DAV_STATE` Durable Object. The same Durable Object holds WebDAV lock records and dead properties, so lock enforcement is consistent across isolates. If the binding is absent, it falls back to per-isolate memory state.
6. **Caching.** Existing paths are cached briefly (60 s); "does not exist" answers are cached for 30 s. Writes through the Worker invalidate immediately, and conditional requests (`If-Match` / `If-None-Match`) always use live validators.
7. **Errors.** TeraBox authentication errors map to `401` with `WWW-Authenticate` so clients retry with fresh credentials; other errnos map to 400/403/404/409/413/416/502/507 as appropriate (see [src/index.ts](../src/index.ts)).

## Source map

| File | Responsibility |
| --- | --- |
| [`src/index.ts`](../src/index.ts) | Entry point: configuration checks, Basic auth, session endpoints, error → HTTP status mapping |
| [`src/terabox.ts`](../src/terabox.ts) | `TeraboxClient`: the private web API — listing, metadata, mkdir, downloads, copy/move/rename/delete, chunked uploads |
| [`src/sign.ts`](../src/sign.ts) | Cookie normalisation, jsToken scraping, RC4-style download signature, chunk-size helpers |
| [`src/md5.ts`](../src/md5.ts) | Dependency-free MD5 (Workers WebCrypto omits MD5; TeraBox chunk checksums need it) |
| [`src/webdav.ts`](../src/webdav.ts) | RFC 4918 surface mapped over `TeraboxClient`, including resumable upload control routes |
| [`src/davxml.ts`](../src/davxml.ts) | XML validation for `PROPFIND` / `PROPPATCH` bodies (malformed input → 400) |
| [`src/davstate.ts`](../src/davstate.ts) | `DavState` Durable Object and store interface for locks, dead properties, and API pacing |
| [`src/login.ts`](../src/login.ts) | Browser session helpers: login/logout, signed open-download tokens (`?ot=`) |
| [`src/viewer.ts`](../src/viewer.ts) | Self-contained browser viewer and chunked uploader, served as HTML for collection GETs |
| [`src/types.ts`](../src/types.ts) | `Env` interface — every runtime setting in one place |

## Runtime configuration

`wrangler.toml` deliberately contains no `[vars]` and sets `keep_vars = true`. Each deployment configures its own secrets and optional Variables in the Cloudflare dashboard or with Wrangler; a future deploy cannot wipe them. The `DavState` Durable Object is declared with `[exports.DavState]` and provisioned automatically on first deploy.

See [Configuration](SETUP.md#configuration) for every setting and its default.

## Testing

- `npm test` runs the Vitest suite against a mocked TeraBox API, covering auth, routing, WebDAV, resumable uploads, the viewer, and the Durable Object store.
- `npm run review` runs `tsc --noEmit`, the tests, and `wrangler deploy --dry-run`. This is the required gate before a pull request.
- Live verification notes and measured TeraBox behaviour live in [live-testing.md](live-testing.md) and [terabox-limits.md](terabox-limits.md).

Logs and request traces are enabled in `wrangler.toml` (10% trace sampling by default). Open the Worker in the Cloudflare dashboard → **Observability → Traces** for a per-request waterfall, or raise the sampling rate temporarily while investigating.
