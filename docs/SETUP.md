# Setup guide

This guide takes you from a TeraBox account to a working WebDAV drive. You do **not** need a server, a domain, or any coding experience for Option A. Most people finish in about 10 minutes.

## What you need

- A **TeraBox account** ([terabox.com](https://www.terabox.com) or your regional mirror).
- A **Cloudflare account** — the free plan is enough. Sign up at [dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up) if you don't have one.
- A desktop browser where you are logged in to TeraBox (to copy your session cookie).
- For Option B only: Git, Node.js 22 or newer, and a terminal.

> **Keep your secrets private.** `USERS` and `COOKIE` are passwords. Never commit them, paste them into an issue, or show them in a screenshot.

## Option A — Deploy from GitHub (recommended)

No terminal needed. Cloudflare builds and deploys the Worker from your own GitHub fork.

### 1. Fork this repository

Open [github.com/taxin404/terabox-webdav-worker](https://github.com/taxin404/terabox-webdav-worker) and click **Fork**. Keep the default name and branch (`main`).

You now have your own copy at `github.com/<your-github-name>/terabox-webdav-worker`. The fork is yours to update and redeploy.

### 2. Connect the fork to Cloudflare

1. Open the [Cloudflare dashboard](https://dash.cloudflare.com/) and go to **Workers & Pages**.
2. Click **Create application** (or **Create**).
3. Choose **Continue with GitHub** (GitLab and *Clone a public repository via Git URL* are also offered). Authorize the Cloudflare GitHub app if this is your first time.
4. Select **your fork** — `your-name/terabox-webdav-worker` — and click **Next**.
5. On **Set up your application**, the defaults are already right:

   | Field | What to use |
   | --- | --- |
   | Project name | Anything you like, for example `terabox-webdav-worker` |
   | Build command | `npm run build` |
   | Deploy command | `npx wrangler deploy` |
   | Preview command | `npx wrangler preview` (optional) |
   | Advanced settings → Path | `/` |

   Cloudflare installs dependencies itself before running the build. Do **not** put `npm install` or `npm ci` in the Build command.
   Preview builds are optional. If you enable them, each Preview gets its own isolated Durable Object because `wrangler.toml` includes a `[previews]` block.
6. Click **Deploy** and wait for the build to finish. You land on the Worker's overview page.

> **About the Worker name:** `wrangler.toml` in this repo names the Worker `terabox`, so the default address is usually `https://terabox.<your-subdomain>.workers.dev`. Always trust the URL shown on the deploy/Worker page.

### 3. Add your two secrets

Open your Worker in the Cloudflare dashboard and go to **Settings → Variables and secrets → Add variable**.

| Secret | Value | Example |
| --- | --- | --- |
| `USERS` | The login(s) for the web page and WebDAV clients | `alice:your-strong-password` |
| `COOKIE` | Your full TeraBox cookie header | `ndus=...; browserid=...; lang=en` |

For each one: enter the key, paste the value, tick **Secret**, then save. Saving shows an **Add variable and deploy** button — click it so the new value goes live.

- `USERS` can hold more than one login: `alice:password1,bob:password2` (or separate them with new lines). Use commas, not spaces, inside a login.
- Not sure how to get `COOKIE`? See [Get your TeraBox cookie](#get-your-terabox-cookie).
- Optional settings such as `PATH` and `TERABOX_DOMAIN` are ordinary Variables, not Secrets. See [Configuration](#configuration).
- Already have a `PATH` set to `/dav/`? Then use `https://<your-worker-url>/dav/` everywhere below. If you leave `PATH` unset (the default), use the Worker URL without `/dav/`.

### 4. Open your Worker in a browser

Open the Worker URL in a browser tab. You should see a sign-in card.

1. Sign in with the username and password you put in `USERS` (the `alice` / `your-strong-password` part — not your Cloudflare or GitHub login).
2. You'll see your TeraBox files. Use **Upload files** to add files, **New folder** to create a folder, and the row menu to open, download, rename, or delete.
3. Uploads from the browser are chunked into small requests, so they work for large files too. Close the tab to sign out.

If the page loads but says the TeraBox session expired, your `COOKIE` is wrong, expired, or for the wrong regional domain — see [First sign-in troubleshooting](#first-sign-in-troubleshooting).

### 5. Mount it as a drive (optional)

If you want the drive in your file manager instead of a browser tab, use **rclone** or another WebDAV client. With the default settings (no `PATH`), your WebDAV address is simply your Worker URL:

```sh
rclone config create terabox webdav \
  url https://terabox.<your-subdomain>.workers.dev/ \
  vendor other \
  user alice \
  pass 'your-strong-password'

rclone lsd terabox:
```

> **Do not add `/dav/` unless you set `PATH=/dav/`.** If `PATH` is unset, `/dav/` points at a TeraBox folder named `dav`, not your account root.

More clients — rclone mount, davfs2, GNOME Files, macOS Finder, Windows Explorer — are in [Connect a client](CLIENTS.md).

## Option B — Deploy from the command line

For people who already use a terminal. You need **Node.js 22 or newer** and Git.

```sh
git clone https://github.com/taxin404/terabox-webdav-worker.git
cd terabox-webdav-worker
npm install --legacy-peer-deps
npx wrangler login
npx wrangler deploy
```

Wrangler prints your Worker URL (for example `https://terabox.<your-subdomain>.workers.dev`). Next, add the same two secrets:

```sh
npx wrangler secret put USERS   # e.g. alice:your-strong-password
npx wrangler secret put COOKIE  # paste your full TeraBox cookie header
```

Paste each value when prompted. Secrets take effect as soon as the command finishes; you do not need to redeploy. Then open your Worker URL in a browser and sign in with `USERS`.

To change optional settings such as `PATH` or `TERABOX_DOMAIN`, edit them in the Cloudflare dashboard under **Settings → Variables and secrets**. Dashboard settings are preserved across future deploys (`keep_vars = true`).

## Get your TeraBox cookie

The Worker uses your TeraBox web session. You copy it once from a logged-in desktop browser.

1. Open [terabox.com](https://www.terabox.com) (or your regional mirror, such as `dm.terabox.com`) and log in.
2. Open **Developer Tools** (press `F12`, or `Ctrl`+`Shift`+`I` / `Cmd`+`Option`+`I`), then choose the **Network** tab.
3. Reload the page (`Ctrl`+`Shift`+`R`, or `Cmd`+`Shift`+`R` on macOS).
4. Click the first request in the list — usually the `document` entry at the top.
5. Open its **Headers** tab, scroll to **Request Headers**, and find the `Cookie:` line.
6. Select the whole cookie value and copy it. Alternatively, right-click the `Cookie:` line and choose **Copy value**. It looks like:

   ```text
   ndus=...; browserid=...; lang=en; ...
   ```

7. Paste that entire string into the `COOKIE` Secret.

Why the full header? `ndus` is the actual TeraBox session cookie, and it is `HttpOnly`, so typing `document.cookie` in the Console will **not** show it. The other cookies are device/locale hints; TeraBox may gate a bare `ndus` value, so the full header is the safe, live-tested option.

Good to know:

- **`ndus` is the session.** It lasts about one year from your last TeraBox login and does not extend on its own. If you log out of TeraBox or change your password, it can expire sooner.
- **`stoken` is not needed.** It is not a TeraBox cookie at all (it belongs to Baidu's `pan.baidu.com`), so ignore advice about adding it.
- **No `JSTOKEN` needed.** The Worker fetches and caches TeraBox's anti-bot token itself. Leave `JSTOKEN` unset unless you know why you need a pre-minted token.
- **Regional accounts:** if you get `errno -6` with a fresh cookie, set the `TERABOX_DOMAIN` Variable to your mirror, for example `https://dm.terabox.com`, then save/deploy.
- **Updating an expired cookie:** copy a fresh cookie the same way, then paste it over the old `COOKIE` Secret in the dashboard (or run `npx wrangler secret put COOKIE` again). No code change or redeploy is needed.

## Configuration

All settings are made per deployment. Secrets are created with the **Secret** checkbox (or `wrangler secret put`); Variables are plain text. The repo ships no credentials.

| Setting | Type | Required | What it does |
| --- | --- | --- | --- |
| `USERS` | Secret | Yes | WebDAV and web-page logins. Comma- or newline-separated `user:password` pairs. Missing or malformed values make the Worker refuse every request with `500 WebDAV server not configured`. |
| `COOKIE` | Secret | Yes | Full TeraBox cookie header from your browser. `ndus` is the session; device hints are optional. |
| `JSTOKEN` | Secret | No | Pre-minted `window.jsToken`. **Leave unset** — the Worker mints and caches its own. |
| `PATH` | Variable | No | Base path for the WebDAV surface, for example `/dav/`. Unset means the Worker root `/`. Everything outside the base path returns 404. |
| `TERABOX_DOMAIN` | Variable | No | TeraBox origin mirror. Defaults to `https://www.terabox.com`. Regional accounts often need `https://dm.terabox.com`; the wrong origin rejects the cookie with `errno -6`. |
| `ROOT_ID` | Variable | No | Only expose one TeraBox folder, for example `/backup`. It becomes the WebDAV root `/`; everything else is invisible. |
| `MIN_GAP_MS` | Variable | No | Minimum gap in milliseconds between TeraBox API calls. Default `400` to stay inside TeraBox's rate limits. |
| `MAX_CHUNK_BYTES` | Variable | No | Maximum upload chunk size in bytes. Default `4194304` (4 MiB). Raising it on a paid Workers plan can speed up premium uploads, but free-plan deployments cannot finish files over 4 GiB. |
| `LOG_PREFIX` | Variable | No | Text prepended to log lines, for example `[prod]`. |

Dashboard Variables and Secrets survive every deploy (`keep_vars = true`). No database, KV namespace, or manual Durable Object setup is required: the `DavState` Durable Object is provisioned automatically on first deploy.

## First sign-in troubleshooting

| What you see | What it means | Fix |
| --- | --- | --- |
| `500 WebDAV server not configured` | `USERS` or `COOKIE` is missing, or `USERS` is malformed | Add both as Secrets. Check `USERS` looks like `alice:password` with no spaces inside a login. |
| Sign-in card says wrong username/password | The login doesn't match `USERS` | Use the exact `USERS` username and password — not your Cloudflare or GitHub login. |
| Signed in, then "Terabox session expired or invalid" (`errno -6`) | Cookie is wrong, expired, or from the wrong region | Copy a fresh cookie. If it still fails, set `TERABOX_DOMAIN` to your regional mirror. |
| Browser page works, but rclone returns 404 | You included `/dav/` without setting `PATH=/dav/`, or you set `PATH` and omitted it | Match the URL exactly: root URL when `PATH` is unset; `<url>/dav/` when `PATH=/dav/`. |
| A folder you expected is missing | `ROOT_ID` is set to a subfolder | Remove `ROOT_ID` to expose the whole account, or browse inside the mounted folder. |
| Upload over ~100 MB fails in a WebDAV client | Cloudflare's free-plan single-request body limit | Use **Upload files** in the browser page — it chunks the file in ≤4 MiB requests. |
| Worker URL says "not found" after setting `PATH` | The page is outside the base path | Open `<worker-url>/dav/` when `PATH=/dav/`. |

More errors and limits are covered in the [FAQ](FAQ.md).

## Local development (optional)

You only need this if you want to change the code. You still need a TeraBox cookie.

```sh
npm install --legacy-peer-deps
cp .dev.vars.example .dev.vars   # edit USERS and COOKIE inside .dev.vars
npm run dev                      # http://localhost:8787
```

`.dev.vars` is gitignored; never commit it. The local server reads it automatically. Run `npm run review` before opening a pull request — see [CONTRIBUTING.md](../CONTRIBUTING.md).
