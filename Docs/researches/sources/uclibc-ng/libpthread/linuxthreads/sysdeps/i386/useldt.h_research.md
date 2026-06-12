# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/i386/useldt.h

## Purpose
Implements i386 LDT or `set_thread_area` based descriptor access for LinuxThreads `THREAD_SELF` and descriptor member operations.

## Important APIs/Data Structures
Defines `struct modify_ldt_ldt_s`, `__modify_ldt`, `THREAD_SELF`, `DO_MODIFY_LDT`, `DO_SET_THREAD_AREA`, `INIT_THREAD_SELF`, `FREE_THREAD`, `THREAD_GETMEM`, `THREAD_GETMEM_NC`, `THREAD_SETMEM`, `THREAD_SETMEM_NC`, `FLOATING_STACKS`, and `ARCH_STACK_MAX_SIZE`.

## Control Flow
Thread initialization installs a descriptor pointing at the pthread descriptor using either `set_thread_area` or `modify_ldt`, with runtime fallback through `__have_no_set_thread_area` when needed. Member access macros use `%gs` offsets for fast descriptor reads/writes.

## Dependencies
Includes `<stddef.h>` and `<stdlib.h>` outside assembler mode. Depends on i386 Linux syscall ABI, `%gs` segment semantics, TLS configuration, and descriptor layout offsets.

## Integration Points
Included by i386 `pt-machine.h`. `pthread.c` calls `INIT_THREAD_SELF`; most files use `THREAD_GETMEM`/`THREAD_SETMEM` indirectly through `internals.h`.

## Risks
Inline assembly constraints, PIC `%ebx` handling, and constant/non-constant offset paths are delicate. Bad descriptor setup breaks all per-thread state access.

## Test/Build Signals
Run i386 thread startup, fork reset, TSD, cancellation, and signal tests with both `set_thread_area` and `modify_ldt` configurations.
