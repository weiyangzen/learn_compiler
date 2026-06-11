# Research: sources/perfetto/ui/src/public/analytics.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/analytics.ts`
- Purpose: public interface for analytics/event/error logging.
- Important symbols: `TraceCategories` union and `Analytics` methods `logEvent`, `logError`, `isEnabled`.
- Integration role: exposed through `App` so plugins/core code can report user actions and failures without binding to an implementation.
- Risk/study note: categories are a fixed string union, so taxonomy expansion requires API edits.
