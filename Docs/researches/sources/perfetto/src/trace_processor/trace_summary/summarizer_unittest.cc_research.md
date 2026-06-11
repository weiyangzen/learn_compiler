# Research: sources/perfetto/src/trace_processor/trace_summary/summarizer_unittest.cc

Source group: `group-007538-cc9150536e7f`
Grouped report: `Docs/researches/groups/group-007538-cc9150536e7f_research.md`

## `sources/perfetto/src/trace_processor/trace_summary/summarizer_unittest.cc`
- Purpose: unit tests for `SummarizerImpl` lazy materialization, invalidation, cleanup, naming, and view/table classification behavior.
- Important coverage areas: unchanged vs changed query rematerialization, auto-drop on removal, chained dependency propagation, nested embedded dependency propagation, deferred old-table drop, multiple summarizer coexistence, summarizer-id namespacing, destructor cleanup, `ShouldUseView` policy, table↔view transitions, pagination against views.
- Dependencies: real `TraceProcessor::CreateInstance`, `NotifyEndOfFile` for SQL-engine init, pbzero builders for specs, gtest/gmock, status matchers.
- Integration role: these tests document intended semantics better than comments alone, especially lazy materialization and race-avoidance around old table lifetime.
- Risks/study notes: tests depend on TP internal tables like `slice` being queryable after `NotifyEndOfFile()` even without loading a trace, which is a useful invariant for future refactors.
