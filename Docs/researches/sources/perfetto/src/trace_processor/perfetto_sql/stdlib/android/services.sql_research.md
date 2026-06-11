# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/services.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/services.sql`
Purpose: reconstructs Android service binding events from request/receive slices and binder transaction metadata. Key symbols: `_bind_dispatch`, `_bind_receive`, `android_service_bindings`; dependencies are `slices.with_context`, `android.binder`, and `graphs.search`. Integration role: links client-side `requestServiceBinding*` activity to server-side `serviceBind:*` handling with process/thread/OOM metadata. Risks/study: bind-sequence parsing and binder correlation are heuristic; async binder and ancestry matching can miss or duplicate edges in noisy traces.
