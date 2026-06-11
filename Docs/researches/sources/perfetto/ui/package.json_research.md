# Research: sources/perfetto/ui/package.json

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/ui/package.json`
- Purpose: npm manifest for the Perfetto Web UI build, test, lint, and runtime dependencies.
- Important configuration: scripts are `build: node build.mjs`, `test: node build.mjs --run-unittests`, `lint: npx eslint . --ext .js,.ts`; runtime stack includes Mithril, protobufjs, Vite, CodeMirror, syntaqlite, zod, echarts; dev stack includes Playwright, Vitest, TypeScript, ESLint, Prettier, Rollup plugins.
- Dependencies/integration: matches the custom build script’s expectations for CLI binaries in `ui/node_modules/.bin` (`pbjs`, `pbts`, `tsc`, `vite`, `vitest`).
- Risks/study notes: `main` is largely irrelevant for a web app; both Rollup-era and Vite-era packages coexist, reflecting transition rather than a minimal dependency surface.
