# Research: sources/musl/src/signal/sigsetjmp_tail.c

## Purpose

This file stores signal-mask state after the architecture-specific sigsetjmp prologue has saved register state.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `__sigsetjmp_tail()`.

Kernel-facing API names referenced in the implementation include: `SYS_rt_sigprocmask`.

## Control Flow

Most functions build the kernel ABI argument shape, perform small POSIX compatibility adjustments, and call the relevant syscall or shared signal helper. Legacy helpers construct temporary masks or dispositions, while waiting functions funnel into sigtimedwait/sigsuspend-style primitives.

## Dependencies

Included headers: `<setjmp.h>`, `<signal.h>`, `"syscall.h"`.

Runtime/library helpers referenced include: `syscall`, `__syscall`.

Kernel ABI dependencies include: `SYS_rt_sigprocmask`.

Behavior depends on hidden internal ABI symbols.

## Integration Points

Symbols such as `__sigsetjmp_tail` integrate this file with the process/thread signal API, sigset_t manipulation helpers, architecture restorer trampolines, and kernel rt_signal syscalls.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Signal masks, restorer trampolines, and async interruption semantics are sensitive to races and reserved signal bits.

## Test/Build Signals

- Build signal: `sources/musl/src/signal/sigsetjmp_tail.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: signal delivery, sigset operations, waits, restorer paths, and legacy wrappers match POSIX behavior under blocked, pending, ignored, and handled signals.
