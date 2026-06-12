# Research: sources/musl/src/signal/sigqueue.c

## Purpose

This file queues a signal with a union sigval payload through rt_sigqueueinfo.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `sigqueue()`.

Kernel-facing API names referenced in the implementation include: `SYS_rt_sigqueueinfo`.

## Control Flow

Most functions build the kernel ABI argument shape, perform small POSIX compatibility adjustments, and call the relevant syscall or shared signal helper. Legacy helpers construct temporary masks or dispositions, while waiting functions funnel into sigtimedwait/sigsuspend-style primitives.

## Dependencies

Included headers: `<signal.h>`, `<string.h>`, `<unistd.h>`, `"syscall.h"`, `"pthread_impl.h"`.

Runtime/library helpers referenced include: `syscall`, `memset`.

Kernel ABI dependencies include: `SYS_rt_sigqueueinfo`.

## Integration Points

Symbols such as `sigqueue` integrate this file with the process/thread signal API, sigset_t manipulation helpers, architecture restorer trampolines, and kernel rt_signal syscalls.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Signal masks, restorer trampolines, and async interruption semantics are sensitive to races and reserved signal bits.

## Test/Build Signals

- Build signal: `sources/musl/src/signal/sigqueue.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: signal delivery, sigset operations, waits, restorer paths, and legacy wrappers match POSIX behavior under blocked, pending, ignored, and handled signals.
