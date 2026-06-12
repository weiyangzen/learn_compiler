# Research: sources/musl/src/select/ppoll.c

## Purpose

Implements ppoll by packing timeout and optional signal mask state for the ppoll syscall.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `ppoll()`.

Important macros/constants in this file include: `_BSD_SOURCE`, `IS32BIT`, `CLAMP`.

Kernel-facing API names referenced in the implementation include: `SYS_ppoll_time64`, `SYS_ppoll`.

## Control Flow

The wrapper converts user timeout structures to the kernel shape when necessary, builds the pselect/ppoll signal-mask argument block for atomic mask replacement, then calls the cancellation-aware syscall path for blocking waits. Return values and errno come directly from the syscall wrapper.

## Dependencies

Included headers: `<poll.h>`, `<signal.h>`, `<errno.h>`, `"syscall.h"`.

Runtime/library helpers referenced include: `syscall`, `__syscall_cp`.

Kernel ABI dependencies include: `SYS_ppoll_time64`, `SYS_ppoll`.

Behavior depends on cancellation-point syscall handling, conditional compilation paths, errno/error propagation.

## Integration Points

Symbols such as `ppoll` integrate this file with event-loop code that waits on file descriptors and with signal-mask code that needs atomic mask replacement during waits.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

## Test/Build Signals

- Build signal: `sources/musl/src/select/ppoll.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: poll/select variants block, time out, return ready descriptor counts, preserve timeout semantics, and apply temporary signal masks atomically.
