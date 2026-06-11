# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/handlerRegistry.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/handlerRegistry.ts`
Purpose: central ordered registry of metric handlers used by the plugin. Key symbols: exported `METRIC_HANDLERS` array and imports for CUJ, blocking-call, notifications, and full-trace handlers. Dependencies/integration: `index.ts` iterates this array to match metrics and dispatch tracks. Risks/study notes: handler overlap is resolved by upstream dedupe logic, not here; TODO shows the registry is expected to grow by metric category.
