# Research: sources/lttng-tools/tests/unit/test_payload.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_payload.cpp`
- Purpose: verifies `lttng_payload` FD-handle storage semantics independently of payload bytes.
- Important symbols: `lttng_payload_push_fd_handle()`, `lttng_payload_view_pop_fd_handle()`, `lttng_payload_view_from_payload()`, `lttng_payload_view_from_view()`, `TEST_COUNT 5`.
- Dependencies: payload/payload-view APIs, `fd_handle`, `fcntl(F_DUPFD)`.
- Integration role: protects ordering and view semantics for SCM_RIGHTS-style ancillary FD transport used by other subsystems.
- Risks/study notes: tests distinguish root-view versus descendant-view pop behavior, which is subtle and important for readers of serialized payloads. No concurrent access or byte-buffer interaction is tested.
