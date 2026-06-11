# Research: sources/lttng-tools/src/common/file-descriptor.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/file-descriptor.cpp`
Implements the move-only C++ RAII wrapper for raw Unix file descriptors. Important symbols are the constructor, move constructor/assignment, destructor, `fd()`, `release()`, and the private `_cleanup()` helper that closes and logs on failure. Dependencies are `unistd.h`, logging, and a few unused-looking includes (`stream-descriptor.hpp`, read/write helpers, limits/algorithm) that likely reflect header coupling or refactoring residue. Integration role: this is the foundational ownership primitive underlying higher-level descriptor classes like `stream_descriptor` and `eventfd`. Study note: closure failures are logged but cannot propagate from the destructor, so callers needing strict close error handling must close explicitly before destruction.
