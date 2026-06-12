# Research: sources/valgrind/coregrind/pub_core_clientstate.h

## Purpose
Declares global client process state that does not fit thread state, mostly initialized once during startup.

## Important APIs/Data Structures
Exports client stack bounds, brk range, auxv pointer, executable/proc pseudo-file fds, rlimits, launcher name, fd limits, freeres wrapper addresses, libc stack-cache workaround pointers, and `VG_(get_client_stack_max_size)`/`VG_(get_initial_client_SP)`.

## Control Flow
Initialization code fills globals while building the client image. Later modules read them to answer syscalls, build stack traces, manage heap/brk, and fake `/proc` files.

## Dependencies
Includes `pub_tool_clientstate.h` and uses kernel-visible types such as `struct vki_rlimit`.

## Integration Points
Interacts with image initialization, syscall wrappers, stack registration, process emulation, glibc freeres, and platform-specific `/proc` handling.

## Risks
The globals are shared mutable state. Consumers must respect initialization order and platform guards. The pthread stack-cache workaround depends on private glibc debug symbols.

## Test/Build Signals
Startup and exec tests should verify stack limits, auxv exposure, brk initialization, fake proc fd behavior, and launcher/child tracing state.
