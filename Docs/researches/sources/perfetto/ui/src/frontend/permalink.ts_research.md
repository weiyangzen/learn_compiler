# Research: sources/perfetto/ui/src/frontend/permalink.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/permalink.ts`
- Purpose: serializes shareable UI state plus optional trace URL, uploads trace/state to GCS, and restores permalinks including limited legacy format recovery.
- Key symbols: `PERMALINK_SCHEMA`, `uploadTraceBlob()`, `createPermalink()`, `loadPermalink()`, `tryLoadLegacyPermalink()`, `updateStatus()`.
- Dependencies/integration: uses state serialization/parsing, `GcsUploader`, `AppImpl.instance.openTraceFromUrl`, analytics, and modal error reporting.
- Risks/study notes: only `FILE`, `ARRAY_BUFFER`, and `URL` trace sources are supported for sharing; app-state parsing failure still attempts to open the trace; legacy conversion preserves only minimal viewport/pinned-track data.
