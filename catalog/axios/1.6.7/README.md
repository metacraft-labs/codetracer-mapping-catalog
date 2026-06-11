# axios 1.6.7

**Status:** placeholder — TODO real catalog entry pending offline build.

## Provenance (when populated)

* **Upstream URL**: `https://cdn.jsdelivr.net/npm/axios@1.6.7/dist/axios.min.js`
* **Sourcemap URL**: `https://cdn.jsdelivr.net/npm/axios@1.6.7/dist/axios.min.js.map`
* **How renames were derived**: `ct-mapping-tools from-sourcemap`.

## Reproduction

```bash
curl -O https://cdn.jsdelivr.net/npm/axios@1.6.7/dist/axios.min.js
curl -O https://cdn.jsdelivr.net/npm/axios@1.6.7/dist/axios.min.js.map
ct-mapping-tools from-sourcemap axios.min.js.map \
  --minified axios.min.js --out axios.min.js.toml
sha256sum axios.min.js > axios.min.js.sha256
```
