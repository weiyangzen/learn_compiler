# Research: sources/perfetto/ui/vite.config.mjs

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/perfetto/ui/vite.config.mjs`
Purpose: Vite-based bundler/transpiler replacement for the older `tsc + rollup` path, with multiple custom plugins and one-bundle-per-process build selection; important symbols/config are `BUNDLE_CONFIGS`, env flags (`NO_SOURCE_MAPS`, `NO_TREESHAKE`, `MINIFY_JS`, `ENABLE_BIGTRACE`, `ENABLE_OPEN_PERFETTO_TRACE`, `IS_MEMORY64_ONLY`), and plugins `pluginEmbedMinimalSourceMap`, `pluginAllPluginsBarrel`, `pluginGenRelativeImports`, `pluginGenWasmGlueEsm`, plus `lezer()`. Dependencies: Vite, Node `fs/path/url`, `source-map`, `@lezer/generator/rollup`, generated `ui/src/gen`, and build.mjs conventions; integration role is producing IIFE bundles/CSS with symlink-aware import rewriting and runtime-embedded minimal sourcemaps. Risks/study notes: build hard-fails without `BUNDLE`, several behaviors depend on symlink canonicalization, source-map minimization rewrites paths heuristically, and CommonJS/UMD handling around generated wasm glue is fragile by design.
