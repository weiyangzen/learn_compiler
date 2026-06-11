# Research: sources/perfetto/ui/src/base/http_utils.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/http_utils.ts`
- Purpose: fetch helpers for timeouts, progress-tracked blob downloads, and serving-root detection.
- Important symbols: `fetchWithTimeout`, `fetchWithProgress`, `getServingRoot`.
- Dependencies: `fetch`, `XMLHttpRequest`, DOM `document.currentScript`, `globalThis`.
- Integration role: network utility layer for asset/data loading and download UX.
- Risks: `fetchWithTimeout` rejects without aborting the underlying fetch; request keeps running. `fetchWithProgress` is XHR-only and blob-only. `getServingRoot` depends on bootstrap/global-script context.
- Study notes: dev mode can override asset root via `__GLOBAL_ASSET_ROOT__`.
