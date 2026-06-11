# Research: sources/lttng-ust/src/common/utils.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/utils.c`
- Purpose: small retrying read helper.
- Important symbols: `lttng_ust_read`.
- Dependencies/configuration: wraps `read(2)` and retries on `EINTR`.
- Integration role: shared utility for internal code that needs “read exactly until EOF/error/len consumed” semantics without duplicating loops.
- Risks: uses pointer arithmetic on `void *buf`, relying on compiler extensions; returns short reads only when underlying read stops progressing.
- Study notes: minimal helper, but its semantics are “best effort full read,” not a strict `readn` that errors on EOF.
