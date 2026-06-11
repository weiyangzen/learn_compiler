# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/buffer_config_page.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/buffer_config_page.ts`
- Purpose: session page for recording mode, buffer sizing, duration, long-trace file limits, flush period, and compression.
- Important symbols/config: `bufferConfigPage()`, `BufferConfigPage`, sliders for buffer/duration/file size/flush, optional compression toggle, mode radio buttons.
- Dependencies/integration: reads/writes `recMgr.recordConfig.traceConfig`, serializes into `ProbesSessionSchema`, uses asset images and `Toggle`.
- Risks/study notes: widget instances are initialized from constructor-time state, so target changes affecting compression capability may require remount; `LONG_TRACE` auto-extends default duration to 6h if unchanged.
