# Research: sources/lttng-tools/src/common/payload-view.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/payload-view.cpp`
- Purpose: implementation of lightweight, non-owning views over payload bytes plus coordinated iteration over attached file-descriptor handles.
- Important symbols: `lttng_payload_view_is_valid()`, the various `*_from_*()` constructors, `lttng_payload_view_get_fd_handle_count()`, and `lttng_payload_view_pop_fd_handle()`.
- Dependencies: `payload-view.hpp`, `payload.hpp`, buffer-view helpers, dynamic pointer arrays, and `fd_handle_get()`.
- Integration role: this is the read-side counterpart to `lttng_payload`; deserializers use nested views to parse subobjects while consuming fd handles in shared order.
- Risks/study notes: views created from another view intentionally share the same fd-handle iterator state; once the source payload/view changes, derived views become invalid; `pop_fd_handle()` acquires a new reference for the caller, so refcount discipline matters.
