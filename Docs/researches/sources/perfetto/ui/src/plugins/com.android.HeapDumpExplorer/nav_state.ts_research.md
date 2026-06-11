# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/nav_state.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/nav_state.ts`
Purpose: typed navigation model plus serializer/parser between internal view state and hash subpage strings. Important symbols: `NavState` tagged union, `NavView`, `stateToSubpage`, `subpageToState`; special encodings like `object_0x...`, `bitmaps_0x...?fk=...`, `flamegraph_objects_<name>`. Dependencies: only browser `URLSearchParams` and TS discriminated unions. Integration role: canonical contract between session/router and view initialization filters. Risks/study notes: parser is permissive and falls back to overview on unknown views or failed numeric parses; comments note router strips query params, so path-only comparisons elsewhere are deliberate; `flamegraph_objects` is a special-case multi-word path and easy place for future regressions if new underscored views are added.
