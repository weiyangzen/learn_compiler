# Research: sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinNotificationsBlockingCall_unittest.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.PinAndroidPerfMetrics/handlers/pinNotificationsBlockingCall_unittest.ts`
Purpose: tests parsing of notifications blocking-call metric keys. Key symbols: several notification method-name examples and invalid non-notification metrics. Dependencies/integration: only checks `pinNotificationsBlockingCallHandlerInstance.match()`. Risks/study notes: no test exposes that `notificationName` is not used in the SQL query.
