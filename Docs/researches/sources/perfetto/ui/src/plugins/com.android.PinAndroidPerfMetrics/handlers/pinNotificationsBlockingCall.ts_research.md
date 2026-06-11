# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinNotificationsBlockingCall.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinNotificationsBlockingCall.ts`
Purpose: parses notification blocking-call metrics and adds a debug slice track for notification blocking calls. Key symbols: `BlockingCallMetricHandler.match()` and `notificationsBlockingCallTrackConfig()`. Dependencies/integration: uses `addDebugSliceTrack`; intended as another handler in the same metric-dispatch plugin. Risks/study notes: parsed `notificationName` is used only in the track title, not in the SQL filter, so the resulting track appears to show all relevant notification blocking calls; regex also stops the name at the first `-`; query depends on `_is_relevant_notifications_blocking_call(...)` being available without an explicit module include here.
