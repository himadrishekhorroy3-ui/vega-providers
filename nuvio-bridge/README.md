
# Vega -> Nuvio Bridge

Turns the [Zenda-Cross/vega-providers](https://github.com/Zenda-Cross/vega-providers)
bundles into a Nuvio-compatible plugin repository for **Nuvio Android (Full APK,
v1.0.1)**. Nuvio's own plugin runtime, player and database are not modified:
this repo only publishes the manifest + provider files that Nuvio's existing
plugin system consumes.

## How it works

```
Zenda-Cross/vega-providers (upstream)
        |  git merge (GitHub Actions, every 12h)
        v
dist/<provider>/{posts,meta,episodes,stream}.js   (original Vega bundles)
        |  nuvio-bridge/build.mjs
        |  - wraps each bundle in an isolated module
        |  - adds axios-over-fetch shim + kvStore stub
        |  - adds getStreams(tmdbId, mediaType, season, episode) adapter
        |  - validates: syntax + load + module.exports.getStreams
        v
nuvio-bridge/site/  ->  GitHub Pages  ->  Nuvio -> Settings -> Plugins
                    ->  Vercel (same output dir, optional)
```

- `getStreams` resolves the TMDB id to title/year (Nuvio injects `TMDB_API_KEY`),
  searches the provider, picks the matching post, walks meta/episodes, then calls
  the original Vega `getStream` and maps results to Nuvio's stream format.
- Providers whose original bundles depend on modules this bridge does not ship
  (for example `autoEmbed`, which has no `posts/meta/stream` trio) are skipped.
- Providers that fail the build-time validation are excluded from the manifest
  and listed in `site/build-report.json`.

## Install in Nuvio (Full APK)

Settings -> Plugins -> Add Repository:

```
https://<your-pages-host>/manifest.json
```

After the first successful "Deploy to GitHub Pages" run, the URL is:

```
https://himadrishekhorroy3-ui.github.io/vega-providers/manifest.json
```

One-time setup: repo Settings -> Pages -> Build and deployment -> Source:
**GitHub Actions**. Then run the workflow once manually (Actions -> Vega -> Nuvio
Bridge -> Run workflow).

## Vercel hosting (optional)

1. Import this repo into Vercel (framework preset: Other).
2. Build command: `node nuvio-bridge/build.mjs`
3. Output directory: `nuvio-bridge/site`
4. Use the Vercel URL + `/manifest.json` in Nuvio.

The generated `site/` directory is intentionally not committed; every host
builds it fresh from the synced `dist/` bundles.

## Local build

```bash
node nuvio-bridge/build.mjs
# output in nuvio-bridge/site/
```

## Honest status / caveats

- The bridge ships the original Vega bundles unmodified inside wrappers, so
  provider behaviour matches upstream, but **every provider still needs a real
  playback test on a device**; build validation proves the plugin loads and
  exposes `getStreams`, not that every site is currently scrapeable.
- Provider settings UIs (`hasSettings`) are not wired in v1; a built-in kvStore
  stub returns defaults.
- Providers using inline DRM streams are skipped.
- If a provider stops working, check `site/build-report.json` and the upstream
  repo; fixes should go upstream, then auto-sync here every 12h.