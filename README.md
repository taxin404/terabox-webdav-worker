<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero.dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/readme/hero.light.svg" />
    <img src="assets/readme/hero.light.svg" width="100%" alt="TeraBox WebDAV Worker: TeraBox mounted as a WebDAV drive through one Cloudflare Worker on the free tier, connecting rclone, Finder, Explorer, davfs2 and GNOME with no VPS and no server bills." />
  </picture>
</p>

<p align="center">
  <a href="https://github.com/taxin404/terabox-webdav-worker/actions/workflows/ci.yml"><img src="https://github.com/taxin404/terabox-webdav-worker/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI status" /></a>
  <a href="https://github.com/taxin404/terabox-webdav-worker/releases"><img src="https://img.shields.io/github/v/release/taxin404/terabox-webdav-worker?color=FF8A3D" alt="Latest release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license" /></a>
  <a href="https://workers.cloudflare.com/"><img src="https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white" alt="Runs on Cloudflare Workers" /></a>
</p>

**TeraBox WebDAV Worker** turns your TeraBox account into a WebDAV network drive that runs entirely on Cloudflare Workers — **completely free on Cloudflare's free tier**, with no VPS, no server bills, and nothing to keep running.

Sign in through your browser to upload and manage files, or mount the same drive in rclone, davfs2, GNOME Files, macOS Finder, Windows Explorer, or any WebDAV client.

## What you get

- **A real WebDAV drive** — list, read, write, move, copy, lock, and delete files with standard WebDAV clients.
- **A browser page included** — open your Worker URL, sign in, and upload, download, rename, or delete files without installing anything.
- **Large uploads that work** — the browser uploader sends files in ≤4 MiB chunks, so it is not blocked by the ~100 MB WebDAV single-request cap on Cloudflare's free plan.
- **Built for the free tier** — one Cloudflare Worker plus one Durable Object. No VPS, database, domain, or monthly bill.
- **Open source** — TypeScript, MIT licensed, tested against a mocked TeraBox API.

## Quick start

Pick the path that fits you. **Option A needs no coding or terminal.**

### Option A — Deploy from GitHub (recommended)

1. **[Fork this repo](https://github.com/taxin404/terabox-webdav-worker/fork)** into your own GitHub account.
2. In the [Cloudflare dashboard](https://dash.cloudflare.com/) go to **Workers & Pages → Create application → Continue with GitHub**, choose **your fork**, keep the default build settings, and click **Deploy**.
3. Open the Worker → **Settings → Variables and secrets** and add two **Secrets**:
   - `USERS` — the login for the page and WebDAV clients, for example `alice:your-strong-password`
   - `COOKIE` — your full TeraBox cookie header ([how to copy it](docs/SETUP.md#get-your-terabox-cookie))
   Save, then click **Add variable and deploy**.
4. Open the Worker URL shown after deploy (the default name in this repo is `terabox`, so it is usually `https://terabox.<your-subdomain>.workers.dev`), sign in with `USERS`, and upload a file.

The complete walkthrough — including the browser page, optional settings, and fixes for common errors — is in **[docs/SETUP.md](docs/SETUP.md)**.

### Option B — Deploy from the command line

You need **Node.js 22 or newer** and Git.

```sh
git clone https://github.com/taxin404/terabox-webdav-worker.git
cd terabox-webdav-worker
npm install --legacy-peer-deps
npx wrangler login
npx wrangler deploy
```

Add your two secrets when prompted:

```sh
npx wrangler secret put USERS   # e.g. alice:s3cret
npx wrangler secret put COOKIE  # paste your full TeraBox cookie header
```

Wrangler prints your Worker URL. Open it in a browser and sign in — or mount it as a drive with rclone:

```sh
# Use the URL printed by wrangler deploy.
# Leave off /dav/ unless you set PATH=/dav/ in Cloudflare.
rclone config create terabox webdav \
  url https://<worker>.<subdomain>.workers.dev/ \
  vendor other \
  user alice \
  pass 'your-strong-password'

rclone lsd terabox:
```

Using the browser page, rclone mount, davfs2, GNOME Files, Finder, or Explorer? See **[docs/CLIENTS.md](docs/CLIENTS.md)**.

## Good to know

- **Free to run:** the Worker is designed for Cloudflare's free Workers plan. You only need a TeraBox account and a Cloudflare account.
- **~100 MB upload cap on WebDAV:** Cloudflare's free plan limits a single request body, so a WebDAV `PUT` larger than ~100 MB fails at the edge. Use **Upload files** on the browser page for larger files — it chunks them up to TeraBox's 4 GiB free-account limit (128 GiB on premium TeraBox plans).
- **Only one setting to watch if you use `/dav/`:** `PATH` is unset by default, so the WebDAV root is your Worker root. If you set `PATH=/dav/`, use `<your-worker-url>/dav/` for both clients and the browser page.
- **Your cookie is the key:** paste the full TeraBox Cookie header. `ndus` is the actual session (about one year); `stoken` is not needed and `JSTOKEN` is automatic. If TeraBox logs you out, update `COOKIE`.
- **Your files stay in TeraBox:** the Worker stores no files. Its Durable Object keeps only WebDAV lock records and dead properties.

## Configuration at a glance

| Setting | Type | Required | What it does |
| --- | --- | --- | --- |
| `USERS` | Secret | Yes | WebDAV and browser logins, e.g. `alice:password,bob:password2` |
| `COOKIE` | Secret | Yes | Full TeraBox cookie header from your browser |
| `PATH` | Variable | No | Serve under a base path such as `/dav/`; unset means the Worker root |
| `TERABOX_DOMAIN` | Variable | No | Regional TeraBox mirror, e.g. `https://dm.terabox.com` |
| `ROOT_ID` | Variable | No | Mount only one TeraBox folder, e.g. `/backup` |
| `MIN_GAP_MS` | Variable | No | Gap between TeraBox calls in ms; default `400` |
| `MAX_CHUNK_BYTES` | Variable | No | Upload chunk cap in bytes; default `4194304` (4 MiB) |
| `LOG_PREFIX` | Variable | No | Prefix for Worker log lines |

Full explanations and error fixes: **[docs/SETUP.md](docs/SETUP.md#configuration)**.

## How it works

The Worker sits between your TeraBox account and everything else. It serves a WebDAV surface for clients and a small browser page for people, talks to TeraBox's private web API with your session cookie, and uses a Durable Object for account-wide request pacing and WebDAV lock state.

Want the module map and request flow? See **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Documentation

| Guide | What's inside |
| --- | --- |
| [Setup guide](docs/SETUP.md) | Fork, deploy, add secrets, copy your cookie, sign in, and configure everything |
| [Connect a client](docs/CLIENTS.md) | rclone, rclone mount + systemd, davfs2, GNOME Files, Finder, Explorer |
| [FAQ and limits](docs/FAQ.md) | Common errors, the 100 MB PUT cap, caching, quotas, and observability |
| [Architecture](docs/ARCHITECTURE.md) | Request flow, source map, runtime configuration, and testing |
| [TeraBox limits](docs/terabox-limits.md) | Live-tested API limits, sessions, upload pipeline, errno table |
| [TeraBox OpenAPI notes](docs/terabox-openapi.md) | Extraction of the official TeraBox Open Platform API docs |
| [Cookie lifetime](docs/ndus-cookie-lifetime.md) | Measured `ndus` lifetime and rotating device cookies |
| [davfs2 investigation](docs/davfs2-etag-hang-investigation.md) | Root cause of the davfs2 `cache_size` re-download loop |
| [Live testing](docs/live-testing.md) | End-to-end verification notes against a real account |

## Contributing

Issues and pull requests are welcome. Read **[CONTRIBUTING.md](CONTRIBUTING.md)** for the local setup, test commands, and sign-off rule, and **[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)** for how we treat each other.

- **Found a bug?** [Open a bug report](https://github.com/taxin404/terabox-webdav-worker/issues/new/choose) — never include your `COOKIE` or passwords.
- **Have a question or idea?** Start a [GitHub Discussion](https://github.com/taxin404/terabox-webdav-worker/discussions).
- **Found a security problem?** Report it privately through **[SECURITY.md](SECURITY.md)** — please do not open a public issue.

## License

MIT © taxin404. See [LICENSE](LICENSE).
