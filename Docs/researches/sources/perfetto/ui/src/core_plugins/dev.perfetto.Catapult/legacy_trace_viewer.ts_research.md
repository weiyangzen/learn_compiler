# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Catapult/legacy_trace_viewer.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Catapult/legacy_trace_viewer.ts`
- Purpose: detects legacy-trace formats and opens them in Catapult, either directly or by converting Perfetto traces to JSON first.
- Important symbols/config: `isLegacyTrace()`, `openFileWithLegacyTraceViewer()`, `openInOldUIWithSizeCheck()`; `CTRACE_HEADER` drives `.ctrace` detection/decompression; 50 MB cutoff determines whether to warn/truncate converted traces.
- Dependencies/integration/risks: uses `FileReader`, `pako.inflate`, `convertToJson`, `assetSrc`, Mithril modals, and a typed `TraceViewerAPI` bridge into `x-profiling-view`. Risks: heuristic format detection (`.trace`, `.txt`) may misclassify; popup blockers require retry modal; large traces may still fail even after warning/truncation.
