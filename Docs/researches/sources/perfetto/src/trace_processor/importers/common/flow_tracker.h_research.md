# Research: sources/perfetto/src/trace_processor/importers/common/flow_tracker.h

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/flow_tracker.h`
Purpose: declaration of flow state management between slices/tracks.

Important symbols/configuration:
- Maintains active flow origin map, pending track-bound flow ends, legacy v1 id maps, and interned arg keys for `name`/`cat`.
- Exposes both raw edge insertion and higher-level flow lifecycle APIs.

Dependencies/integration:
- Depends on storage ids and `TraceProcessorContext`; actual slice interaction is implementation-side.

Risks/study notes:
- `v1_id_counter_` is `uint32_t` while `FlowId` is `uint64_t`; enough for typical use but still a finite local id pool.
- The legacy v1 path carries extra arg metadata not present in raw `FlowId` usage.
