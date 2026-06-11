# Research: sources/perfetto/ui/src/assets/bigtrace.html

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/bigtrace.html`
- Purpose: bootstrap shell for Bigtrace UI, providing an early loading spinner, failure screen, cache-clearing helper, and dynamic bundle selection.
- Important symbols/config: `<body data-perfetto_version='{"filled_by_build_js":"."}'>` is the deployment hook; `TIMEOUT_MS = 60000`; script chooses `localStorage.perfettoUiChannel || 'stable'`, resolves a version from the JSON map, then loads `version + '/bigtrace/bigtrace_bundle.js'`.
- Dependencies/integration: body is expected to be fully replaced by `bigtrace/index.ts`; deploy tooling patches the `data-perfetto_version` attribute; uses browser storage APIs, Cache Storage, and Service Worker registration APIs.
- Risks/study notes: if the version attribute is malformed, `JSON.parse` will fail before the app loads; the error UI assumes DOM nodes survive until bootstrap replaces the body; pinned-version fallback is `'.'`, which intentionally loads assets from the current directory.
