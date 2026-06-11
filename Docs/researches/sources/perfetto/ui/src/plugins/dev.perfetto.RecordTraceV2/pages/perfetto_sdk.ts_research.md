# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/perfetto_sdk.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/perfetto_sdk.ts`
Purpose: exposes a page for enabling Perfetto SDK `track_event` categories from the UI. Important symbols: `perfettoSDKRecordSection()`, `trackEvent()`, `TRACK_EVENT_CATEGORIES`, and the `TypedMultiselect<string>` plus `Textarea` for curated and manual category entry. Dependencies/integration: calls `tc.addTrackEventDisabledCategories('*')` first, then selectively re-enables chosen/manual categories. Risks/study notes: the built-in category list is intentionally incomplete (`TODO` notes device querying is not implemented), so real coverage depends on manual category entry.
