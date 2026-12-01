# CrateStream-providers

Provider bundle repository for the CrateStream app. Currently ships one provider, `movieBoxWeb`.

## Layout

```
providers/
  types.ts              shared contract types (do not fork per provider)
  providerErrors.ts     throwProviderError helper
  <providerName>/       one folder per provider
    catalog.ts  posts.ts  meta.ts  episodes.ts  stream.ts  settings.ts
manifest.json           provider index consumed by the app
dist/                   built bundles (generated, committed)
build-bundled.js        builds every folder under providers/ automatically
```

## Build

```
npm ci
npm run build        # writes dist/<providerName>/*.js
npm run test:unit    # builds, then runs the offline unit tests
```

## Add a provider

1. Create `providers/<providerName>/` with `catalog.ts`, `posts.ts`, `meta.ts`, `stream.ts`
   (required) and optionally `episodes.ts` and `settings.ts`. Import types from `../types`.
2. Add an entry to `manifest.json`:
   ```json
   { "display_name": "My Provider", "value": "<providerName>", "version": "1.0",
     "icon": "assets/<providerName>.png", "type": "global", "disabled": false }
   ```
   `value` must equal the folder name. Add `"hasSettings": true` if you ship `settings.ts`.
3. `npm run build`. The build fails with a clear error if a folder has no manifest entry.
4. Bump `version` in the manifest whenever a provider changes so apps refresh their cache.
5. Commit `dist/` together with the source.
