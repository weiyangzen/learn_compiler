# Research: sources/perfetto/src/trace_processor/importers/common/flow_tracker.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/flow_tracker.cc`
Purpose: tracks begin/step/end flow events and materializes `FlowTable` edges between slices.

Important symbols/configuration:
- `Begin`, `Step`, `End` overloads work either directly on `SliceId` or by binding to the currently-open slice on a `TrackId`.
- Pending end events can wait for the next slice on a track via `pending_flow_ids_map_`.
- `GetFlowIdForV1Event` maps legacy v1 `(source_id, cat, name)` tuples onto synthetic `FlowId`s.
- `InsertFlow` optionally adds `name`/`cat` args for v1 flows.

Dependencies/integration:
- Uses `SliceTracker` to discover the topmost open slice on a track.
- Writes rows into `FlowTable` and increments stats on invalid/missing flow structure.

Risks/study notes:
- Direction is corrected by comparing slice timestamps, not by call order.
- Missing enclosing slices are counted and ignored.
- `close_flow` controls lifecycle; misuse can leak or prematurely remove flow state.
