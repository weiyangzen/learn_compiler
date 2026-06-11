# Research: sources/perfetto/ui/src/assets/index.html

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/index.html`
- Purpose: bootstrap shell for the main Perfetto UI, analogous to `bigtrace.html` but with longer timeout and asset preloading.
- Important symbols/config: `TIMEOUT_MS = 120000`; reads `data-perfetto_version`, uses `perfettoUiChannel` from localStorage, preloads `frontend.css`, `MaterialSymbolsOutlined.woff2`, and `Roboto.woff2`, then loads `version + '/frontend_bundle.js'`.
- Dependencies/integration: body is replaced by `frontend/index.ts`; build/deploy tooling rewrites the version map; preload paths assume the versioned serving root layout.
- Risks/study notes: preloads are hardcoded and only cover a small asset subset, so bundle/layout renames must be kept in sync manually; malformed version-map JSON or storage access failures can break bootstrap before the app starts.
