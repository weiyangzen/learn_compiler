# Research: sources/perfetto/ui/pnpm-lock.yaml

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/pnpm-lock.yaml`
- Purpose: pnpm v6 lockfile that pins the full UI dependency graph for reproducible installs and builds.
- Important configuration: top-level runtime deps center on Mithril, CodeMirror 6, protobufjs, esbuild, ECharts, zod, pako, and UUID; dev toolchain centers on Rollup 4, Vite 6, Vitest 4, Playwright/Puppeteer, ESLint 9, Sass, and TypeScript 5.5.2.
- Dependencies/integration: multiple packages bring platform-specific optional binaries (`@esbuild/*`, `@rollup/rollup-*`), so install behavior depends on OS/CPU; toolchain packages require modern Node, with many dev packages requiring Node 18+ and Vitest/Happy DOM pushing toward Node 20+.
- Risks/study notes: there are deliberate multi-version splits (`esbuild` 0.21 runtime vs 0.25 dev, `zod` 4 direct vs zod 3 transitively via Chromium BiDi, two `devtools-protocol` versions). That is normal but worth tracking for bundle size, API drift, and debugging dependency-origin issues.
