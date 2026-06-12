# Research: sources/musl/src/signal/sigtimedwait.c

## Purpose

This file waits for queued signals with timeout support through rt_sigtimedwait.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `do_sigtimedwait()`, `sigtimedwait()`.

Important macros/constants in this file include: `IS32BIT`, `CLAMP`.

Kernel-facing API names referenced in the implementation include: `SYS_rt_sigtimedwait_time64`, `SYS_rt_sigtimedwait`.

## Control Flow

Most functions build the kernel ABI argument shape, perform small POSIX compatibility adjustments, and call the relevant syscall or shared signal helper. Legacy helpers construct temporary masks or dispositions, while waiting functions funnel into sigtimedwait/sigsuspend-style primitives.

## Dependencies

Included headers: `<signal.h>`, `<errno.h>`, `"syscall.h"`.

Runtime/library helpers referenced include: `syscall`, `__syscall_cp`.

Kernel ABI dependencies include: `SYS_rt_sigtimedwait_time64`, `SYS_rt_sigtimedwait`.

Behavior depends on cancellation-point syscall handling, conditional compilation paths, errno/error propagation.

## Integration Points

Symbols such as `do_sigtimedwait`, `sigtimedwait` integrate this file with the process/thread signal API, sigset_t manipulation helpers, architecture restorer trampolines, and kernel rt_signal syscalls.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Signal masks, restorer trampolines, and async interruption semantics are sensitive to races and reserved signal bits.

## Test/Build Signals

- Build signal: `sources/musl/src/signal/sigtimedwait.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: signal delivery, sigset operations, waits, restorer paths, and legacy wrappers match POSIX behavior under blocked, pending, ignored, and handled signals.
