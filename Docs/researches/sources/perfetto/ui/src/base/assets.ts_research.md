# Research: sources/perfetto/ui/src/base/assets.ts

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/base/assets.ts`
- Purpose: centralizes asset URL generation relative to the UI serving root.
- Important symbols/config: module-global `rootUrl`, `initAssets()`, and `assetSrc(relPath)`.
- Dependencies/integration: depends on `getServingRoot()` from `http_utils`; comments say `initAssets()` must run once during bootstrap in direct script context.
- Risks/study notes: if `initAssets()` is skipped, `assetSrc()` falls back to raw relative paths because `rootUrl` stays `''`; path concatenation assumes callers pass correctly formed relative paths.
