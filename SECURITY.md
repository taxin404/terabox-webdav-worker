# Security

Please don't report a vulnerability in a public issue.

Report it privately instead at https://github.com/taxin404/terabox-webdav-worker/security/advisories/new (the **Report a vulnerability** button on the **Security** tab). Tell us what you found, how to reproduce it, and which version or commit you tried. Only the maintainers can see the report.

We'll reply within a week, and we'll credit you in the advisory unless you'd rather we didn't.

## Supported versions

Security fixes are made against the latest `main` and the latest release. If you are running an older fork, update it before reporting.

## Keep your secrets secret

`COOKIE` and `USERS` are credentials. Never share them in an issue, screenshot, log, or public fork. If a cookie or password leaks, rotate it immediately: copy a fresh TeraBox cookie into the `COOKIE` Secret, change `USERS`, and redeploy.
