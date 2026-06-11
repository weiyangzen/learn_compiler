# Research: sources/perfetto/ui/build.mjs

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/ui/build.mjs`
- Purpose: central custom UI build/dev orchestration layer handling wasm builds, asset copying, proto generation, TS type-checking, Vite bundling, service worker manifests, optional HTTP serving, and test execution.
- Important symbols/config: global `cfg` stores output layout and feature flags; `RULES` maps file changes to rebuild actions; `main()` parses many CLI/env options including serve/watch/test/wasm/debug/bigtrace/engine bench/open-trace; `prepareBuildLock()` prevents concurrent writers to one out dir.
- Dependencies/integration: coordinates Python (`write_version_header.py`), repo `tools/gn`/`tools/ninja`, `pbjs`/`pbts`, `tsc`, `vite`, `vitest`, Emscripten, repo assets, generated wasm modules, and a repo-local symlink structure under `ui/out` and `ui/src/gen`.
- Build graph role: replaces conventional separate build tools with a hand-rolled pipeline optimized for very fast incremental rebuilds; in watch+serve mode Vite dev server handles the frontend while worker/service-worker/wasm artifacts still come from filesystem outputs.
- Risks/study notes: very stateful and side-effect heavy; many conventions are path-encoded; task deduping is by JSON-serialized identity; watch mode spans child processes, fs watchers, HTTP middleware, and symlink maintenance; there is little abstraction boundary, so changes here can easily perturb build correctness, versioned asset paths, or dev/prod parity.
