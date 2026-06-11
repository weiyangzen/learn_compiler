# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/record_page.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/record_page.ts`
Purpose: main RecordTraceV2 page shell, menu, subpage routing, shared-config loading, and compact recording controls. Important symbols: `RecordPageV2`, `RecordingCtl`, `DEFAULT_SUBPAGE`, `PERSIST_EVERY_MS`, `PROBE_ORDER`, and `loadShared()`. Dependencies/integration: uses `RecordingManager` for page registry, config/session state, tracing start/stop, and persistence; instantiates `Probe` components for probe pages. Risks/study notes: `loadShared()` fetches remote config without explicit network/error handling; `RecordingCtl.view()` schedules repeated `setTimeout(...m.redraw...)` calls while recording; `PROBE_ORDER` uses key `perfetto_sdk`, but the page id in `perfetto_sdk.ts` is `track_event`, so ordering falls back to default.
