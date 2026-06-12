# Research: sources/newlib-cygwin/newlib/libc/stdio/local.h

## Purpose
Defines private stdio interfaces, locking helpers, stream-orientation macros, buffering helpers, and prototypes shared by the newlib stdio implementation.

## Important APIs/Data Structures
Key APIs/data structures are the `FILE` private fields accessed through macros, `_newlib_flockfile_*`, `_newlib_sfp_lock_*`, `CHECK_INIT`, `cantwrite`, `HASUB`/`FREEUB`, `HASLB`/`FREELB`, `ORIENT`, and prototypes such as `__srefill_r`, `__smakebuf_r`, `__sread`, `__swrite`, `__sseek`, and `_svfprintf_r`.

## Control Flow
This header has compile-time control flow rather than runtime flow: single-threaded builds elide locks, POSIX-thread builds disable cancellation around critical sections, and default builds wrap `_flockfile`/`_funlockfile` or stream-list locks. Callers include the header, run `CHECK_INIT` before stream work, and then use the buffer and orientation macros around read/write paths.

## Dependencies
Depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdlib.h`, `unistd.h`, optional `io.h`, and optional pthread cancellation support. It also names internal syscalls and reentrant allocation/error APIs used across stdio.

## Integration Points
This is the private contract connecting public wrappers, core read/write/refill code, nano formatters/scanners, and stream allocation/cleanup. Changes here affect nearly every C file in this group.

## Risks
Macro critical sections open braces in the start macro and close them in the end macro, so caller structure must remain paired. Lock-elision flags, cancellation state restoration, stream orientation, and ungetc buffer freeing are all ABI-sensitive because they touch private `FILE` state.

## Test/Build Signals
Build signals are successful compilation across single-threaded, pthread, and unlocked variants. Runtime signals come from stdio tests that cover initialization, locking, wide/byte orientation, ungetc cleanup, and read/write setup.
