# Research: sources/lttng-tools/src/common/payload.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/payload.hpp`
- Purpose: declaration header for the payload transport object and lifecycle helpers.
- Important symbols: `struct lttng_payload` with `buffer` and private `_fd_handles`, plus init/copy/reset/clear/push APIs.
- Dependencies: dynamic array/buffer and `fd-handle.hpp`.
- Integration role: common ABI for message assembly before higher-level code turns it into views or sends it over sockets.
- Risks/study notes: comments clearly separate “reusable empty state” (`clear`) from full teardown (`reset`), which is important for long-lived buffers.
