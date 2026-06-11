# Research: sources/lttng-tools/src/common/eventfd.cpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/eventfd.cpp`
Implements the `lttng::eventfd` RAII wrapper on top of Linux `eventfd(2)`. The constructor selects `EFD_CLOEXEC` and optionally `EFD_SEMAPHORE`, then initializes the `stream_descriptor` base with the new fd; `increment()` and `decrement()` forward to inherited read/write helpers and rethrow as formatted `runtime_error`s. Dependencies are the local `eventfd.hpp`, exception/format helpers, `common/readwrite.hpp`, and the kernel `sys/eventfd.h` API. Integration role: it gives higher-level C++ code a typed synchronization primitive with exception-based error handling rather than raw syscalls. Study note: semantics depend on the `stream_descriptor` base for actual read/write behavior, and the blocking behavior of `decrement()` is explicitly inherited from `eventfd` semaphore mode.
