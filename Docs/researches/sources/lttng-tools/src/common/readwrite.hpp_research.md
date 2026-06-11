# Research: sources/lttng-tools/src/common/readwrite.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/readwrite.hpp`
- Purpose: declaration header for the EINTR/partial-transfer-safe read/write helpers.
- Important symbols: `lttng_read()`, `lttng_write()`.
- Dependencies: `common/macros.hpp`, `<unistd.h>`.
- Integration role: shared low-level API for consistent POSIX I/O behavior across the codebase.
- Risks/study notes: the contract explicitly says values lower than requested count indicate an error path may have occurred, which is stricter than naïve POSIX wrappers.
