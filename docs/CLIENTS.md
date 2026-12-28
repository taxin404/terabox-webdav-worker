# Connect a WebDAV client

Your WebDAV address is your Worker URL, with one rule:

- **`PATH` unset (default):** use `https://terabox.<your-subdomain>.workers.dev/`
- **`PATH=/dav/` (or another base):** use `https://terabox.<your-subdomain>.workers.dev/dav/`

Use the same username and password you set in the `USERS` Secret. Replace `terabox.<your-subdomain>.workers.dev` in the examples below with your real Worker hostname.

> **Uploading a file over ~100 MB?** A single WebDAV `PUT` is capped at about 100 MB by Cloudflare's free-plan request limit. Use **Upload files** on the browser page (or the TeraBox app) for files that large — see [FAQ](FAQ.md#limitations).

## rclone

Register the remote:

```sh
rclone config create terabox webdav \
  url https://terabox.<your-subdomain>.workers.dev/ \
  vendor other \
  user alice \
  pass 'your-strong-password'

rclone lsd terabox:
```

If you set `PATH=/dav/`, add `/dav/` to the URL: `url https://terabox.<your-subdomain>.workers.dev/dav/`.

Uploads are buffered in memory and sent to TeraBox in chunks. `rclone config create` only registers the remote; to use it as a real directory on Linux, mount it with FUSE:

```sh
sudo mkdir -p /mnt/terabox   # /mnt is root-owned; your user only needs it to exist
rclone mount terabox: /mnt/terabox \
  --vfs-cache-mode full \
  --daemon            # run in the background

ls /mnt/terabox               # normal directory from here on
fusermount -u /mnt/terabox    # unmount (fusermount3 -u on newer distros)
```

- `--vfs-cache-mode full` writes through a local disk cache (`~/.cache/rclone`), which makes large-file playback, seeking, and random reads usable; without it, every read makes a fresh pass through the Worker. Keep that cache directory on a disk with room for your biggest open file.
- Drop `--daemon` to keep the mount in the foreground (`Ctrl-C` unmounts).
- `--read-only` is available if you only ever browse.
- Files show up empty until written — rclone uploads on close, like davfs2.

### Autostart at login (systemd user unit)

Create `~/.config/systemd/user/terabox-rclone.service` (adjust the rclone path to `command -v rclone`). Pre-create the mountpoint first — a user unit cannot `mkdir` in root-owned `/mnt`:

```sh
sudo mkdir -p /mnt/terabox
```

```ini
[Unit]
Description=rclone FUSE mount of the TeraBox WebDAV worker
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStartPre=/usr/bin/mkdir -p /mnt/terabox
ExecStart=/usr/bin/rclone mount terabox: /mnt/terabox --vfs-cache-mode full
# fusermount3 -u on distros that only ship fusermount3
ExecStop=/bin/fusermount -u /mnt/terabox
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

```sh
systemctl --user daemon-reload
systemctl --user enable --now terabox-rclone
```

Use a system unit in `/etc/systemd/system/` instead if the remote was created with `sudo rclone config`.

## davfs2 (Linux)

Mount it like any WebDAV server. Non-root mounts require an `/etc/fstab` entry (davfs2's own rule). The examples below assume no `PATH`; append `/dav/` if you set `PATH=/dav/`.

```fstab
https://terabox.<your-subdomain>.workers.dev/ /mnt/terabox davfs noauto,user,uid=1000,gid=1000 0 0
```

Then `mount /mnt/terabox` (no sudo). Credentials go in `~/.davfs2/secrets` (or `/etc/davfs2/secrets` for system-wide mounts), one line per URL with three whitespace-separated fields — `URL user password`. davfs2's parser does **not** split `user:password` on a colon: that form parses as username-only and triggers an interactive password prompt.

```text
https://terabox.<your-subdomain>.workers.dev/ alice your-strong-password
```

Recommended `~/.davfs2/davfs2.conf`:

```conf
cache_size 2048   # MiB — CRITICAL, see warning below
delay_upload 0    # write back on close, not 10 s later
gui_optimize 1    # one PROPFIND per directory instead of per-file stats
use_locks 0       # skip advisory LOCK round-trips
buf_size 64       # larger kernel read/write buffer (16 default)
```

> **`cache_size` is not optional if you open large files.** davfs2's built-in default is **50 MiB**. While a file bigger than that is open, the cache tidy enforces the limit by deleting *every* cached file — including the large file's own cache entry — so the next open restarts the download from zero, forever. Set `cache_size` above your largest file. Full root-cause analysis: [davfs2-etag-hang-investigation.md](davfs2-etag-hang-investigation.md).

Two behaviors worth knowing:

- davfs2 **downloads an entire file on `open()`** (it never sends `Range`) and is single-threaded — a multi-gigabyte video ties up the mount while it downloads (~1.5 MB/s; a 1.1 GB file took ≈ 12 minutes in the investigation). Use rclone for those files.
- `lost+found/` in the mount is davfs2's own directory for failed uploads — it exists only in the client's view, never on the server.

## gvfs / GNOME Files (Linux)

Nautilus and GNOME apps mount WebDAV through `gvfsd-dav` (no config file). From the sidebar choose **Other Locations** → connect to `dav://terabox.<your-subdomain>.workers.dev/` (with `/dav/` appended if you set `PATH=/dav/`) and answer the credential prompt once. The share then appears under `/run/user/<uid>/gvfs/`.

Two measured behaviors worth knowing:

- **Directory opens.** gvfsd-dav probes ~40 plausible cover-art names (`AlbumArt.jpg`, `cover.png`, `thumb.*`, …) for *every* directory view. The Worker remembers upstream "does not exist" answers for 30 s, so repeat views and re-mounts stop paying a real TeraBox round-trip per fake name; the first view of each name still costs one upstream call by design.
- **Pasting files bigger than ~100 MB fails** with a useless `HTTP Error: (null)` dialog — that is the free-plan edge cap on a single request body (gvfs uploads each file as one `PUT`), not a Worker or network fault, and nothing partial is left behind. For those files use **Upload files** on the browser page, or the TeraBox app/web. Files under ~100 MB are unaffected on every client.
- **Slow video-player close.** If mpv (or any GIO-backed player) takes up to ~60 s to close a video opened through the gvfs path, that is a gvfsd-dav/libsoup interaction, not the Worker: one in-flight ranged read is released only by libsoup's 60 s read timeout. Measured 2026-10-18: the same file closes in <0.1 s over a local WebDAV server and in ~0.04 s with mpv straight over HTTPS. Fine result: browse/copy with gvfs, but open media directly:

```sh
mpv https://USER:PASSWORD@terabox.<your-subdomain>.workers.dev/path/file.mkv
```

If you use `PATH=/dav/`, include `/dav` before the file path. A small wrapper script or Nautilus custom action keeps credentials out of your shell history.

## macOS Finder

1. In Finder choose **Go → Connect to Server** (`Cmd+K`).
2. Enter your Worker URL: `https://terabox.<your-subdomain>.workers.dev/` — add `/dav/` only if you set `PATH=/dav/`.
3. Choose **Registered User** and enter your `USERS` username and password.
4. The drive appears in Finder and the sidebar.

## Windows Explorer

1. Open **File Explorer → This PC → Map network drive** (or right-click **This PC → Add a network location**).
2. Enter your Worker URL: `https://terabox.<your-subdomain>.workers.dev/` — add `/dav/` only if you set `PATH=/dav/`.
3. Enter your `USERS` username and password when prompted.

Windows' built-in WebDAV client (WebClient) must be running and accepts HTTPS Basic auth. If you only need occasional access, the browser page is the simplest option; for large uploads, always use **Upload files** there.

## Other WebDAV clients

Anything that speaks WebDAV over HTTPS should work: use your Worker URL (`/` by default, or `/dav/` with `PATH=/dav/`) and your `USERS` credentials. No anonymous read mode exists — every request needs Basic auth.

For errors and limits, see [FAQ](FAQ.md).
