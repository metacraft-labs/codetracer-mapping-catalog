# vue 3.4.21

**Status:** placeholder — TODO real catalog entry pending offline build.

## Provenance (when populated)

* **Upstream URL**: `https://cdn.jsdelivr.net/npm/vue@3.4.21/dist/vue.global.prod.js`
* **Sourcemap URL**: not shipped with the global build — derive via
  `ct-mapping-tools infer` against a downloaded
  `vue@3.4.21/dist/vue.runtime.global.js`.

## Reproduction

```bash
curl -O https://cdn.jsdelivr.net/npm/vue@3.4.21/dist/vue.global.prod.js
# No upstream sourcemap; use `infer` against the non-prod build.
curl -O https://cdn.jsdelivr.net/npm/vue@3.4.21/dist/vue.global.js
ct-mapping-tools infer vue.global.prod.js vue.global.js \
  --language js --out vue.global.prod.js.toml
sha256sum vue.global.prod.js > vue.global.prod.js.sha256
```
