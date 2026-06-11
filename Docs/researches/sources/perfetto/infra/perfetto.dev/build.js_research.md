# Research: sources/perfetto/infra/perfetto.dev/build.js

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/build.js`
- Purpose: local docs-site build/serve entrypoint for `perfetto.dev`; validates build deps, runs `gn` + `ninja site`, optionally watches source trees and serves `out/.../site` over HTTP.
- Important symbols: `cfg` carries CLI/runtime state; `ninjaBuild()` generates with `enable_perfetto_site=true`; `startServer()` serves `cfg.outDir/site`; `watchDir()` wires rebuild-on-change; `exec()` centralizes `spawnSync` with exit checking.
- Dependencies: Node core modules plus `argparse`; external repo tools `tools/install-build-deps`, `tools/gn`, `tools/ninja`.
- Integration role: developer workflow companion to Cloud Build; watch set shows site generation depends on `docs`, `protos`, `python`, and trace-processor table sources.
- Risks: `ensureDir(..., clean=true)` wipes the output dir up front; `fs.watch(..., {recursive:true})` is platform-sensitive; watcher rebuilds synchronously on every change with no debounce; local server only maps a few MIME types and otherwise defaults to `text/html`.
- Study notes: the deps filter intentionally excludes the full UI/Wasm toolchain; serving path traversal is blocked via `path.relative()`.
