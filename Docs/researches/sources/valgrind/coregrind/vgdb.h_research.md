# Research: sources/valgrind/coregrind/vgdb.h

## Purpose
This header defines declarations shared by `vgdb.c` and platform-specific `vgdb-invoker` implementations. It centralizes logging macros, fatal allocation wrappers, shared-memory globals, shutdown state, and the required invoker backend interface.

## Important APIs/Data Structures
- Global declarations: `timestamp`, `debuglevel`, `shutting_down`, `shared32`, and `shared64`.
- `timestamp_str(Bool produce)` formats optional timestamps.
- Logging/error macros: `TSFPRINTF`, `DEBUG`, `PDEBUG`, `ERROR`, and `XERROR`.
- Allocation wrappers: `vmalloc(size_t size)` and `vrealloc(void *ptr, size_t size)`.
- Invoker interface: `invoker_restrictions_msg`, `invoker_cleanup_restore_and_detach`, `invoker_invoke_gdbserver`, and `invoker_valgrind_dying`.

## Control Flow
`vgdb.c` owns the shared globals and calls invoker functions when it needs platform-specific process manipulation. Invoker backends use the logging macros, allocation wrappers, shared-memory pointers, and shutdown flag while attaching to or cleaning up target Valgrind processes.

## Dependencies
The header includes `pub_core_basics.h`, `pub_core_vki.h`, `pub_core_gdbserver.h`, and `<sys/types.h>`. `pub_core_gdbserver.h` supplies `VgdbShared32` and `VgdbShared64`.

## Integration Points
Every `vgdb-invoker-*.c` file implements this interface. `vgdb.c` uses it without knowing whether the backend is ptrace, FreeBSD ptrace, Solaris `/proc`, or a stub.

## Risks
The macros evaluate variadic arguments in conditional expressions and call `exit(1)` in `XERROR`, so they are not neutral logging helpers. Invoker cleanup may run from pthread cleanup/cancellation paths, so functions using these shared globals must be careful about partially initialized state.

## Test/Build Signals
Successful linkage of exactly one invoker backend is the main build signal. Runtime signals include timestamped diagnostics, debug-level filtering, allocation failure behavior, and cleanup calls during interrupted vgdb sessions.
