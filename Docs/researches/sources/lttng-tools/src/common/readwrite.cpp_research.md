# Research: sources/lttng-tools/src/common/readwrite.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/readwrite.cpp`
- Purpose: robust wrappers around `read(2)` and `write(2)` that retry `EINTR` and continue until all requested bytes are transferred or a partial/error condition occurs.
- Important symbols: `lttng_read()` and `lttng_write()`.
- Dependencies: `readwrite.hpp`, `common/compat/errno.hpp`, POSIX `read`/`write`.
- Integration role: low-level I/O primitive reused by other abstractions such as pipes and stream descriptors.
- Risks/study notes: the wrappers reject counts larger than `SSIZE_MAX`; on error after a partial transfer, they return the number of bytes transferred instead of `-1`, so callers must treat “short read/write” as failure-capable, not only EOF.
