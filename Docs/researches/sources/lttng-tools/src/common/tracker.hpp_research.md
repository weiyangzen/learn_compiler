# Research: sources/lttng-tools/src/common/tracker.hpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/tracker.hpp`
- Purpose: declarations and core data structures for process-attribute tracker values and collections.
- Important symbols: `struct process_attr_value`, `struct lttng_process_attr_values`, serialization/deserialization APIs, equality/hash/copy/destruction helpers, `process_attr_value_from_comm()`.
- Dependencies: `buffer-view.hpp`, `dynamic-array.hpp`, `sessiond-comm.hpp`, LTTng tracker/error headers.
- Integration role: shared contract between tracker implementation and any code serializing tracker filters to/from session daemon protocol buffers.
- Risks: public struct layout exposes raw owning `char *` fields, so lifetime discipline depends on always using the provided copy/destroy helpers.
- Study notes: `_lttng_process_attr_values_get_count()` is intentionally prefixed to avoid collision with a public API name.
