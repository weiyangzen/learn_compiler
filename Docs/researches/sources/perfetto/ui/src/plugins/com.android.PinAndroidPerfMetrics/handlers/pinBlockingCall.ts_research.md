# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinBlockingCall.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinBlockingCall.ts`
Purpose: parses blocking-call metrics, pins the CUJ, and adds blocking-call debug tracks, with an extra frame track for a specific per-frame aggregation. Key symbols: `BlockingCallMetricHandler.match()`, `pinSingleCuj()`, `blockingCallTrackConfig()`, `getFrameIdWithMaxDurationBlockingCall()`, and `frameWithMaxDurBlockingCallTrackConfig()`. Dependencies/integration: uses `expandProcessName`, `addJankCUJDebugTrack`/`addLatencyCUJDebugTrack`, `addDebugSliceTrack`, and trace-processor queries including `android.frame_blocking_calls.blocking_calls_aggregation`. Risks/study notes: `addMetricTrack()` calls `pinSingleCuj()` without `await`; SQL is built by string interpolation; `blockingCallName` regex stops at `-`, so names containing hyphens would parse badly.
