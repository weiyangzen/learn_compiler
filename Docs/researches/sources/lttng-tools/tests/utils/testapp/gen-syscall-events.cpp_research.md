# Research: sources/lttng-tools/tests/utils/testapp/gen-syscall-events.cpp

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-syscall-events.cpp`
Purpose: syscall generator for kernel tracing tests, focused on predictable `openat`/`read`/`close` activity and safe string-argument capture.

Important symbols/configuration: `prefault_string()` touches one byte per page to fault-in string pages before tracing; `open_read_close()` issues raw syscalls rather than libc wrappers; main waits on a start file, then operates on two supplied paths.

Dependencies/integration: depends on `utils.h`, `common/error.hpp` macros for logging, and raw `syscall(2)`. Used where PID tracking or syscall argument capture is under test.

Risks: `prefault_string()` advances by page size, so it assumes NUL-terminated readable input and is only a mitigation, not a correctness guarantee; tracing expectations depend on specific syscall numbers and wrapper bypass.

Study notes: the comment explicitly documents a known tracer limitation around page faults during syscall argument capture.
