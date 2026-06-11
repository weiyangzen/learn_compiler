# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinBlockingCall_unittest.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinBlockingCall_unittest.ts`
Purpose: verifies blocking-call metric parsing, including `_per_frame` variants. Key symbols: valid cases for process/CUJ/call/aggregation extraction and invalid non-blocking metrics. Dependencies/integration: tests only `pinBlockingCallHandlerInstance.match()`. Risks/study notes: no tests for the CUJ pinning fallback, SQL emitted for tracks, or the extra “frame with max duration blocking call” path.
