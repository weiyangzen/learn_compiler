# Research: sources/lttng-tools/src/common/payload-view.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/payload-view.hpp`
- Purpose: defines the `lttng_payload_view` structure and documents its ownership/iterator semantics.
- Important symbols: `struct lttng_payload_view`, creation helpers from payload/view/buffer/raw memory, and fd-handle accessors.
- Dependencies: `common/buffer-view.hpp`, `common/dynamic-array.hpp`, forward declarations of `lttng_payload` and `fd_handle`.
- Integration role: makes payload deserialization composable by letting aggregate objects hand restricted subviews to child parsers.
- Risks/study notes: the `_fd_handles` array is stored by value but not owned by the view; the private iterator-sharing rules are subtle and central to correct fd consumption order; comments make clear that a payload should be consumed through a view, not directly.
