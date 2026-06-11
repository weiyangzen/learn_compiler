# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinCujMetricHandler.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinCujMetricHandler.ts`
Purpose: extracts only the CUJ name from CUJ-scoped jank metrics and pins the CUJ track itself. Key symbols: `PinCujMetricHandler.match()` and `pinSingleCuj()`. Dependencies/integration: complements `pinCujScoped.ts`; both can react to the same metric, one to pin the CUJ track and one to add janky-frame slices. Risks/study notes: process capture exists in the regex but is discarded; no dedupe within the handler; result handling from `addJankCUJDebugTrack` is ignored.
