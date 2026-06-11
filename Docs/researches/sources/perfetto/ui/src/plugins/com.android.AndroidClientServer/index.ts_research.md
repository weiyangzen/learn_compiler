# Research: sources/perfetto/ui/src/plugins/com.android.AndroidClientServer/index.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidClientServer/index.ts`
- Purpose: command-only plugin for exploring binder client/server dependency chains starting from a slice.
- Key symbols: command `com.android.ShowClientServerDependencies`, large SQL pipelines creating `__binder_for_slice_<id>` and `__enhanced_binder_for_slice_<id>` temp tables, repeated `addDebugSliceTrack()`.
- Dependencies/integration: requires binder and graph/search SQL modules, uses omnibox prompt for slice ID, and debug track helpers.
- Risks/study notes: heavy use of dynamic SQL/table names from user-provided slice IDs; creates temp tables per invocation and adds one debug track per resulting binder segment, so this can be expensive/noisy.
