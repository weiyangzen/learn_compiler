# Research: sources/perfetto/ui/src/plugins/com.example.State/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.example.State/index.ts`
Purpose: example of permalink-persisted plugin state using a mounted store. Key symbols: `createStore`, `migrate(initialState)`, `ctx.mountStore(...)`, and the `Show ExampleState counter` command. Dependencies/integration: depends on `QueryPagePlugin` to surface the stored counter via a query-results tab. Risks/study notes: mount-store key is `com.example.SkeletonStore`, which does not match the plugin ID and could confuse readers.
