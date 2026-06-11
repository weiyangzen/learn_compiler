# Research: sources/lttng-tools/src/common/file-descriptor.hpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/file-descriptor.hpp`
Declares the `lttng::file_descriptor` class as a non-copyable, move-only RAII wrapper. The public API is minimal: construct from raw fd, move operations, destructor, `fd()`, and `release()`. Dependency surface is just `<cstddef>`. Integration role: it establishes the base ownership contract for C++ fd-managing abstractions in this directory. Study note: because the constructor only asserts validity, passing `-1` is a programmer error, not a recoverable runtime path.
