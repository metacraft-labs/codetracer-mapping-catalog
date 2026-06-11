# tinylib 1.0.0

Hand-crafted fixture used by the §P8 catalog framework tests. The
"library" is a single one-line minified bundle:

```
function a(b,c){return b+c;}function d(e){return e*2;}var f=a(1,2);var g=d(f);
```

(That is the same content as the §P3 lodash fixture's minified bundle —
the lodash test fixture is reused for tinylib so the catalog framework
test exercises a real, parseable minified source without depending on
network access to a CDN.)

## Provenance

* `tinylib.min.js.toml` — hand-curated by mapping the single-letter
  bindings (`a, b, c, d, e, f, g`) to the original names from the
  generating source (`add, left, right, double, value, sum, doubled`).
* `tinylib.min.js.sha256` — SHA-256 of the minified one-liner above.

This entry is the catalog's "smoke test" — the autoload tests in
`codetracer/src/db-backend/tests/catalog_autoload.rs` use it to drive
the full opt-in apply flow without touching the real network.
