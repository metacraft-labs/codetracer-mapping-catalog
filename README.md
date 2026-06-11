# codetracer-mapping-catalog

Curated, versioned **TOML rename lists** for the JavaScript libraries
developers actually load from CDNs (jsDelivr, unpkg, cdnjs).

CodeTracer's replay-server consumes these lists at trace-open time to
surface human-readable identifier names (`array` instead of `e`, `result`
instead of `t`) inside the value-stream view when the recording contains
minified bundles whose content hash matches a cataloged release.

Companion to
[`codetracer-specs/Planned-Features/Column-Aware-Tracing-And-Deminification.milestones.org`](https://github.com/metacraft-labs/codetracer-specs)
§P8.

## Layout

```
codetracer-mapping-catalog/
├── README.md                              # this file
├── index.toml                             # machine-readable index of all entries
└── catalog/
    └── <library>/
        └── <version>/
            ├── <file>.toml                # the rename list (P5 TOML schema)
            ├── <file>.sha256              # SHA-256 of the minified bundle the list covers
            └── README.md                  # per-entry provenance + reproduction recipe
```

The directory layout is intentionally flat and human-curatable: each
entry is one rename TOML, one sha256 file, and one README. There are no
generated files or build steps — `git clone` and you're done.

## How replay-server uses the catalog

When opening a trace, the replay-server scans every recorded source for
which no sibling `renames.toml` exists. For each such source it computes
the SHA-256 of the on-disk content and looks it up in this catalog's
`index.toml`. On a match:

* If the `CT_CATALOG_AUTOLOAD` env var is **unset**, the server logs a
  friendly line:
  ```
  found catalog mapping for lodash@4.17.21 (sha256 5a3c...) — set CT_CATALOG_AUTOLOAD=1 to apply
  ```
  and leaves the recording alone.

* If `CT_CATALOG_AUTOLOAD=1` is set, the server copies the cataloged
  TOML to `<recording-dir>/renames.toml` and applies it the same way an
  explicit, user-authored `renames.toml` would have been applied.

The opt-in default is deliberate: users get visibility into what the
catalog would do without surrendering control.

## Contributing an entry

1. Compute the SHA-256 of the minified bundle as it ships:
   ```bash
   sha256sum lodash.min.js
   ```
2. Produce the rename TOML with one of `ct-mapping-tools`'s subcommands:
   * `from-sourcemap` if the upstream ships a `.map` with `names[]`.
   * `infer` for a minified+original source pair where no sourcemap is
     available.
   * `infer-llm` for minified-only sources (best-effort).
   * Hand-curated entries are also welcome for small libraries.
3. Drop the files under
   `catalog/<library>/<version>/<file>.toml` /
   `<file>.sha256` / `README.md`.
4. Add a new `[[entry]]` row to `index.toml`.

The per-entry README MUST document the upstream URL, the tool used to
derive the renames, and a reproduction recipe.

## What's in the catalog right now

* `tinylib/1.0.0` — hand-crafted fixture used by the catalog framework's
  own tests. Real entry, fully populated.
* `lodash/4.17.21`, `jquery/3.7.0`, `react/18.3.1`, `vue/3.4.21`,
  `axios/1.6.7`, `moment/2.30.1` — **placeholders**: the directory
  layout, per-entry README, and index row are in place; the SHA-256s
  and rename lists are zero-filled pending an offline build from the
  upstream CDN. See each entry's `README.md` for the reproduction
  recipe.

The framework is the deliverable for §P8; populating each placeholder
is a follow-up that can run anywhere with network access to the CDNs.
