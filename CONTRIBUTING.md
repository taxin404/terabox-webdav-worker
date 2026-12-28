# Contributing to TeraBox WebDAV Worker

Thanks for helping make TeraBox WebDAV Worker better. Here's how to get a change in without surprises.

## Before you start

- **Claim an issue by commenting on it,** so two people don't build the same thing. You'll be assigned.
- **For anything big, open an issue first.** It's cheaper to agree on the shape before writing code.
- **Never paste secrets** (`COOKIE`, `USERS`, or your Worker URL if you want to keep it private) into an issue, PR, or screenshot. Redact them first.
- **Security problems go through [SECURITY.md](SECURITY.md),** never a public issue.

## Development setup

You need **Node.js 22 or newer**. For local work you also need a TeraBox account and a copy of its session cookie (see [docs/SETUP.md](docs/SETUP.md#get-your-terabox-cookie)).

```sh
npm install --legacy-peer-deps
cp .dev.vars.example .dev.vars   # then fill in USERS and COOKIE
npm run dev                      # http://localhost:8787
```

`.dev.vars` is gitignored. Never commit real credentials.

Useful checks:

| Command | What it does |
| --- | --- |
| `npm test` | Runs the Vitest suite against a mocked TeraBox API |
| `npm run typecheck` | Type-checks with `tsc --noEmit` |
| `npm run build` | Type-check plus a Wrangler dry-run build |
| `npm run review` | Type-check + tests + dry-run deploy — run this before opening a PR |

New behavior should come with tests. Security-sensitive changes get a careful review; see `AGENTS.md` for the project's review discipline.

## Pull requests

- Branch from `main`, and keep each PR to one change.
- Update the docs when you change setup steps, commands, configuration, limitations, or behavior. The README is the front door; [docs/SETUP.md](docs/SETUP.md) is the detailed guide.
- Sign off every commit with `git commit -s`. That's the [Developer Certificate of Origin](https://developercertificate.org/): you're saying you have the right to contribute the change. CI checks for it.
- Make sure `npm run review` passes locally. CI runs the same gate.
- If your PR comes from a fork, its CI waits until a maintainer has read the diff and approved the run. That's normal, not a sign anything's wrong.
- If `main` moves on, click **Update branch** on your PR. We won't push to your branch.

## When a pull request goes quiet

If a PR has had no activity for 30 days, a maintainer checks in. At 60 days we either close it or finish it ourselves and credit you. There's no stale bot.
