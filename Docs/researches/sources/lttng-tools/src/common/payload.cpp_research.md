# Research: sources/lttng-tools/src/common/payload.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/payload.cpp`
- Purpose: manages `lttng_payload`, which packages serialized bytes plus referenced `fd_handle` objects for IPC.
- Important symbols: `lttng_payload_init()`, `lttng_payload_copy()`, `lttng_payload_reset()`, `lttng_payload_clear()`, `lttng_payload_push_fd_handle()`.
- Dependencies: dynamic buffer/array helpers, `fd_handle_copy/get/put`, and error logging.
- Integration role: base transport container used by serializers that need to move both data and OS file descriptors between processes.
- Risks/study notes: copy duplicates fd handles rather than sharing raw ints; `clear()` preserves allocated capacity for reuse, while `reset()` fully releases resources; push acquires a reference on success, so callers must not assume ownership transfer without refcount effects.
