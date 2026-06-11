# moment 2.30.1

**Status:** placeholder — TODO real catalog entry pending offline build.

## Provenance (when populated)

* **Upstream URL**: `https://cdn.jsdelivr.net/npm/moment@2.30.1/min/moment.min.js`
* **Sourcemap URL**: `https://cdn.jsdelivr.net/npm/moment@2.30.1/min/moment.min.js.map`
* **How renames were derived**: `ct-mapping-tools from-sourcemap`.

## Reproduction

```bash
curl -O https://cdn.jsdelivr.net/npm/moment@2.30.1/min/moment.min.js
curl -O https://cdn.jsdelivr.net/npm/moment@2.30.1/min/moment.min.js.map
ct-mapping-tools from-sourcemap moment.min.js.map \
  --minified moment.min.js --out moment.min.js.toml
sha256sum moment.min.js > moment.min.js.sha256
```
