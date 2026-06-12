# Research: sources/uclibc-ng/libc/sysdeps/linux/x86_64/sigaction.c

## Purpose

`sigaction.c` adapts the public x86_64 `sigaction` API to the Linux `rt_sigaction` syscall and installs the architecture signal-restorer trampoline.

## Important APIs and Data Structures

Visible declarations include macros `SA_RESTORER`, `RESTORE`, `RESTORE2`, `types or tagged layouts sigaction`, `old_kernel_sigaction`, `functions __libc_sigaction`, `and assembly/public labels sigaction`, `__libc_sigaction. Direct include inputs are errno.h`, `stddef.h`, `signal.h`, `string.h`, `sys/syscall.h`, `bits/kernel_sigaction.h`.

## Control Flow

The wrapper converts user `struct sigaction` into the kernel layout, sets `SA_RESTORER` and the restorer address, invokes the syscall, and copies old action data back when requested.

## Dependencies

The C implementation depends on local includes `errno.h`, `stddef.h`, `signal.h`, `string.h`, `sys/syscall.h`, `bits/kernel_sigaction.h`, the x86_64 syscall ABI, libc errno and alias/visibility helpers, and any public structures whose offsets are consumed by assembly or the kernel.

## Integration Points

It connects libc signal handlers, kernel signal frames, `bits/sigcontext*` layouts, and the assembly restorer sequence used to return from a signal.

## Risks

Signal ABI risk is high: wrong restorer code, mask size, flag translation, or old-action copying can break signal delivery or return only under asynchronous conditions.

## Test and Build Signals

Useful signals are target compilation, symbol/alias inspection, and a small runtime exercise that covers success and error returns. For context routines, include stack switching and signal-mask checks; for syscall error paths, verify errno and return values.
