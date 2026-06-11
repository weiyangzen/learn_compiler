# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/multi_trace_controller.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/multi_trace_controller.ts`
- Purpose: controller/state machine for multi-trace selection and asynchronous per-file analysis.
- Important symbols/config: `LoadingError` union drives modal footer state; `addFiles()` assigns UUIDs and starts `analyzeTrace()`; format errors containing `(ERR:fmt)` are rewritten to a friendlier message.
- Dependencies/integration/risks: depends on `TraceAnalyzer`, `uuidv4`, and callback hooks for redraw/lifecycle tracking. Risks: `analyzeTrace()` stores the original array index, so removing/reordering traces during in-flight analysis can cause stale index writes; current UI mitigates removal by disabling delete while any analysis runs.
