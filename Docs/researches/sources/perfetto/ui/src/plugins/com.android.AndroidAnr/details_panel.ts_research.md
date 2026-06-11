# Research: sources/perfetto/ui/src/plugins/com.android.AndroidAnr/details_panel.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidAnr/details_panel.ts`
- Purpose: details panel for Android ANR track events, including summary metadata and “go to process” navigation.
- Key symbols: `AnrDetailsPanel`, `AnrInfo`, `load()`, `goToProcess()`.
- Dependencies/integration: uses selection-enriched fields, ad hoc SQL to locate main thread track, `ProcessThreadGroupsPlugin`, `navigate.ts` helpers, `DetailsShell`/`Section`/`Tree`, timestamp/duration widgets.
- Risks/study notes: `load()` trusts extra selection fields by cast rather than schema; SQL is built with `extra.upid` interpolation; navigation falls back from main-thread track to process group URI.
