# Troubleshooting and limits

## Questions people ask first

**Does it cost anything?** No. The Worker runs on Cloudflare's free Workers plan, with one Durable Object and no VPS, database, or paid add-on required. Your TeraBox account's own free-tier limits still apply. A paid Cloudflare plan is optional and only raises the single-request upload cap.

**Where are my files stored?** In your TeraBox account, and nowhere else. The Worker stores no files. Its Durable Object keeps only WebDAV lock records and dead properties, which are advisory metadata.

**Do I need to keep a server running?** No. There is nothing to keep alive — Cloudflare runs the Worker when a request arrives.

**Is there a browser page, or only WebDAV?** Both. Open your Worker URL in a browser, sign in with your `USERS` login, and you get a file page with upload, download, rename, delete, and new-folder actions. Closing the tab signs you out. If you set `PATH=/dav/`, open `<your-worker-url>/dav/`.

**Why does rclone show a single `dav` folder (or 404)?** You probably used `/dav/` in the URL without setting `PATH=/dav/`. With `PATH` unset, the WebDAV root is the Worker root — drop `/dav/`.

## Troubleshooting

**`500 {"error":"WebDAV server not configured"}`?**

`USERS` or `COOKIE` is missing, or `USERS` is malformed. The Worker fails closed until both are set. Add them as Secrets under **Settings → Variables and secrets** (tick the **Secret** checkbox) and save. Make sure each `USERS` entry is `user:password`, separated by commas or newlines, with no spaces inside a login.

**Browser page loads, but sign-in fails?**

Use the exact username and password from `USERS` — not your Cloudflare or GitHub account. If you changed `USERS`, make sure the latest deployment picked it up.

**Browser page shows "Terabox session expired or invalid" after a successful sign-in?**

Your `USERS` login worked, but TeraBox rejected `COOKIE`. Copy a fresh full cookie header from the Network tab (see [Get your TeraBox cookie](SETUP.md#get-your-terabox-cookie)) and update the Secret. If it still fails, set `TERABOX_DOMAIN` to your regional mirror.

**`401 Unauthorized` / `WWW-Authenticate` loops in a WebDAV client?**

Either the WebDAV credentials are wrong, or the TeraBox session died. TeraBox-side failures are mapped to HTTP 401 so clients re-authenticate:

- `errno -6 / -1 / 6`: expired `ndus` or wrong origin (`TERABOX_DOMAIN`)
- `-19`: TeraBox wants a verification code
- `450016 / 400141 / 4000023`: invalid session, IP gate, or jsToken problem

Copy a fresh cookie first. See [Get your TeraBox cookie](SETUP.md#get-your-terabox-cookie).

**Why do I get `errno -6` even with a fresh cookie?**

Almost always the wrong origin for your account region. Set `TERABOX_DOMAIN` to your mirror (for example `https://dm.terabox.com`) and redeploy/save.

**Do I need a `stoken` in my COOKIE?**

No. TeraBox never issues `stoken` (it's a `pan.baidu.com` field). TeraBox uploads were verified live without it. See [terabox-limits.md](terabox-limits.md) §5.

**Do I need to set `JSTOKEN`?**

No — leave it unset. The Worker mints and caches the jsToken itself against its own IP. A browser-minted token may fail from a datacenter IP. See [Configuration](SETUP.md#configuration).

**`507 Insufficient storage`?**

That is your TeraBox plan's cap: files over 4 GiB on free accounts (`errno 58`), or account space exhausted (`errno -10 / -32`). See [terabox-limits.md](terabox-limits.md) §1.

**`404` for a file that exists?**

`errno -9` (not found) maps to HTTP 404. Also check `ROOT_ID`: if you mount only a subtree, everything outside it is invisible and 404s.

**How do I refresh my COOKIE when it expires?**

The `ndus` cookie lives about one year total (fixed lifetime). Re-copy the full cookie header from your browser, then update `COOKIE` in the dashboard or run `wrangler secret put COOKIE` again. The next request picks it up; no code change is needed.

**What breaks if `DavState` / `DAV_STATE` is removed?**

Locks and dead properties fall back to per-isolate memory state: correct per request, but not shared across isolates. The Worker keeps serving.

## Limitations

- **Single-request body ≈ 100 MB on Cloudflare's free plan**: a WebDAV `PUT` is one request, so uploading a file bigger than ~100 MB through any WebDAV client (gvfs/Nautilus, rclone, davfs2, Finder, Explorer) fails at Cloudflare's edge before this Worker runs. gvfs shows it as a useless `HTTP Error: (null)` dialog; rclone returns a 413. Nothing arrives partially. Use the **built-in uploader on the Worker page** (browser → **Upload files**) — it sends chunks of ≤4 MiB and handles files up to TeraBox's free-plan ~4 GiB ceiling (128 GiB on premium TeraBox plans). Files under ~100 MB are unaffected on every client. A Workers paid plan raises the request cap (Business 200 MB, Enterprise default 500 MB).
- **`USERS` / `COOKIE` are required** — unset, the Worker answers `500 {"error":"WebDAV server not configured"}` for everyone. There is no anonymous read mode.
- **Non-zero `Depth` `PROPFIND` returns children** (same policy as the drive WebDAV workers); infinite-depth listings are not crawled.
- **Downloads go through a TeraBox CDN link with `Range` support**; `HEAD` streams nothing — the upstream body is cancelled after the headers.
- **TeraBox is the source of truth**: quotas, file-size caps, rate gates, and regional origin rules all come from the account. The full reference (errno table, gates, upload pipeline) is [terabox-limits.md](terabox-limits.md).
- **Staleness envelope for repeated stats**: existing paths are cached for 60 s, missing paths ("does not exist" answers) for **30 s** — so a file created *outside* the Worker (phone app, web UI) can stat as missing for up to 30 s after its creation. Writes through the Worker invalidate immediately, and requests carrying `If-Match` / `If-None-Match` always see live validators.
- **Davfs2 cache warning**: if you mount with davfs2 and open large files, set `cache_size` above your largest file or davfs2 will re-download from zero forever. See [Connect a client](CLIENTS.md#davfs2-linux).

## Observability

Logs and request traces are enabled in `wrangler.toml`. Open the Worker in the Cloudflare dashboard → **Observability → Traces** for a per-request waterfall: handler time, every TeraBox fetch, and Durable Object calls. Traces sample 10% of requests (`head_sampling_rate = 0.1`) — raise it to `1` temporarily when chasing a slow mount, then put it back. Logs are collected automatically (Free plan: 200k events/day, 3-day retention).
