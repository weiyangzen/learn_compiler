# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinCujScoped_unittest.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinCujScoped_unittest.ts`
Purpose: tests regex parsing for CUJ-scoped jank metrics. Key symbols: launcher/systemui examples, weighted/unweighted cases, and invalid full-trace/blocking-call cases. Dependencies/integration: validates `pinCujScopedJankInstance.match()` output shape. Risks/study notes: no verification of generated temp tables, focus behavior, or weighted SQL filtering.
