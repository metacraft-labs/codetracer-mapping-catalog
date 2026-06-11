# react 18.3.1

**Status:** placeholder — TODO real catalog entry pending offline build.

## Provenance (when populated)

* **Upstream URL**: `https://cdn.jsdelivr.net/npm/react@18.3.1/umd/react.production.min.js`
* **Sourcemap URL**: ditto with `.map` suffix.
* **How renames were derived**: `ct-mapping-tools from-sourcemap`.

## Reproduction

```bash
curl -O https://cdn.jsdelivr.net/npm/react@18.3.1/umd/react.production.min.js
curl -O https://cdn.jsdelivr.net/npm/react@18.3.1/umd/react.production.min.js.map
ct-mapping-tools from-sourcemap react.production.min.js.map \
  --minified react.production.min.js --out react.production.min.js.toml
sha256sum react.production.min.js > react.production.min.js.sha256
```
