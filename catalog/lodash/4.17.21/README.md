# lodash 4.17.21

**Status:** placeholder — TODO real catalog entry pending offline build.

## Provenance (when populated)

* **Upstream URL**: `https://cdn.jsdelivr.net/npm/lodash@4.17.21/lodash.min.js`
* **Sourcemap URL**: `https://cdn.jsdelivr.net/npm/lodash@4.17.21/lodash.min.js.map`
* **How renames were derived**: `ct-mapping-tools from-sourcemap` over
  the upstream sourcemap (which ships a populated `names[]` array).

## Reproduction

```bash
curl -O https://cdn.jsdelivr.net/npm/lodash@4.17.21/lodash.min.js
curl -O https://cdn.jsdelivr.net/npm/lodash@4.17.21/lodash.min.js.map
ct-mapping-tools from-sourcemap lodash.min.js.map \
  --minified lodash.min.js --out lodash.min.js.toml
sha256sum lodash.min.js > lodash.min.js.sha256
```

The `index.toml` at the catalog root MUST be edited to reflect the
computed sha256.
