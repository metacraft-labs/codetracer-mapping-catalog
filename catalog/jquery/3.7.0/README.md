# jquery 3.7.0

**Status:** placeholder — TODO real catalog entry pending offline build.

## Provenance (when populated)

* **Upstream URL**: `https://cdn.jsdelivr.net/npm/jquery@3.7.0/dist/jquery.min.js`
* **Sourcemap URL**: `https://cdn.jsdelivr.net/npm/jquery@3.7.0/dist/jquery.min.map`
* **How renames were derived**: `ct-mapping-tools from-sourcemap`.

## Reproduction

```bash
curl -O https://cdn.jsdelivr.net/npm/jquery@3.7.0/dist/jquery.min.js
curl -L -o jquery.min.js.map https://cdn.jsdelivr.net/npm/jquery@3.7.0/dist/jquery.min.map
ct-mapping-tools from-sourcemap jquery.min.js.map \
  --minified jquery.min.js --out jquery.min.js.toml
sha256sum jquery.min.js > jquery.min.js.sha256
```
