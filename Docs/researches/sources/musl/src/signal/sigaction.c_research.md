# Research: sources/musl/src/signal/sigaction.c

## Purpose

This file installs or queries signal handlers while adapting musl sigaction layout to the kernel syscall ABI.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `__get_handler_set()`, `__libc_sigaction()`, `__sigaction()`, `sigaction()`.

Kernel-facing API names referenced in the implementation include: `SYS_rt_sigprocmask`, `SYS_rt_sigaction`.

## Control Flow

Most functions build the kernel ABI argument shape, perform small POSIX compatibility adjustments, and call the relevant syscall or shared signal helper. Legacy helpers construct temporary masks or dispositions, while waiting functions funnel into sigtimedwait/sigsuspend-style primitives.

## Dependencies

Included headers: `<signal.h>`, `<errno.h>`, `<string.h>`, `"syscall.h"`, `"pthread_impl.h"`, `"libc.h"`, `"lock.h"`, `"ksigaction.h"`.

Runtime/library helpers referenced include: `syscall`, `__syscall`, `memcpy`, `sigaction`.

Kernel ABI dependencies include: `SYS_rt_sigprocmask`, `SYS_rt_sigaction`.

Behavior depends on weak aliases for public or compatibility symbols, conditional compilation paths, errno/error propagation, stdio or internal locking.

## Integration Points

Symbols such as `__get_handler_set`, `__libc_sigaction`, `__sigaction`, `sigaction` integrate this file with the process/thread signal API, sigset_t manipulation helpers, architecture restorer trampolines, and kernel rt_signal syscalls.

## Risks

- Pointer arithmetic, caller-provided lengths, and allocation failure handling need exact bounds behavior to preserve C/POSIX semantics.

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Signal masks, restorer trampolines, and async interruption semantics are sensitive to races and reserved signal bits.

## Test/Build Signals

- Build signal: `sources/musl/src/signal/sigaction.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: signal delivery, sigset operations, waits, restorer paths, and legacy wrappers match POSIX behavior under blocked, pending, ignored, and handled signals.
