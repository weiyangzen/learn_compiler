# Research: sources/valgrind/coregrind/pub_core_syswrap.h

## Purpose
Declares syscall wrapper orchestration, thread syscall state, thread cleanup/reaping, fd leak reporting, and platform-specific syscall support.

## Important APIs/Data Structures
Exports `VG_(main_thread_wrapper_NORETURN)`, `VG_(client_syscall)`, `VG_(post_syscall)`, syscall state queries/clearing, interrupted syscall fixup, `VG_(reap_threads)`, `VG_(cleanup_thread)`, preopened-fd tracking, shutdown continuation pointer, Solaris context/dataseg helpers, FreeBSD capability mode, and fd error callbacks.

## Control Flow
The main thread wrapper starts client execution. Syscall exits enter `client_syscall`, run pre/post wrapper logic, update thread state, and call `post_syscall`. Shutdown reaps/cleans threads and calls the registered main shutdown continuation.

## Dependencies
Includes `pub_core_basics.h`, `pub_core_threadstate.h`, and `pub_core_tooliface.h`.

## Integration Points
Central bridge among scheduler, syscall tables, tools, signals, address-space updates, fd tracking, thread cleanup, Solaris/FreeBSD platform services, and final shutdown.

## Risks
Interrupted syscall fixup must preserve restart semantics. The shutdown function pointer avoids module cycles but must be initialized once. fd error callbacks integrate with core error manager and must match error comparison/printing contracts.

## Test/Build Signals
Tests should cover normal and interrupted syscalls, restart behavior, blocking syscall detection/wakeup, fd leak reports, thread cleanup/reap, shutdown continuation, and platform-specific Solaris/FreeBSD paths.
