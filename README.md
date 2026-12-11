# what to listen? — Deno retirement notice

This branch is a static-only placeholder for the old Deno Deploy host.

It deliberately contains no client app, server, or API code: every request is
served the migration notice in `public/index.html`, pointing visitors to
<https://what-to-listen.palpfiction.dev>.

## Deploy

The app configuration is in `deno.json`: it serves `public/` as a static site,
with SPA fallback enabled so all old paths show the notice.

Connect this branch in the Deno Deploy dashboard and use:

- **Runtime:** static site
- **Static directory:** `public`
- **Single page app mode:** enabled

The dashboard is the simplest option if your local Deno is older than 2.4. With
Deno 2.4 or newer you can also deploy from the CLI:

```sh
deno deploy
```
