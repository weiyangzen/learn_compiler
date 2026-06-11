# Research: sources/perfetto/ui/vitest.config.mjs

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/perfetto/ui/vitest.config.mjs`
Purpose: standalone Vitest config decoupled from the bundle-oriented Vite config; important settings are `root: __dirname`, `lezer()` plugin, `process.env.NODE_ENV = "test"`, `environment: "happy-dom"`, and include globs for `_unittest.ts` and `_jsdomtest.ts`. Dependencies: Vitest config API and Lezer grammar compilation; integration role is stable test discovery even when invoked from build output directories. Risks/study notes: it intentionally does not inherit the full Vite plugin/resolution stack, so test/runtime differences versus production bundling can surface.
