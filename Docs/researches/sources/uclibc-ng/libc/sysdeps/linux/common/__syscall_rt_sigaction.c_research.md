# Research: sources/uclibc-ng/libc/sysdeps/linux/common/__syscall_rt_sigaction.c

## Purpose
Defines the raw `rt_sigaction` syscall wrapper used by higher-level signal setup code.

## Important APIs/Data Structures
Exports `__syscall_rt_sigaction(int, const struct sigaction *, struct sigaction *, size_t)` via `_syscall4` when `__NR_rt_sigaction` exists.

## Control Flow
No runtime logic; the wrapper forwards signum, new action, old action, and sigset size to the kernel.

## Dependencies
Includes `<sys/syscall.h>` and `<signal.h>` under `__NR_rt_sigaction`.

## Integration Points
Used by libc signal APIs to install handlers on modern Linux signal ABI targets.

## Risks
The size argument must match the kernel sigset ABI; wrong structure assumptions affect every signal handler installation.

## Test/Build Signals
Compile on rt-sigaction architectures; runtime tests should install handlers, query old handlers, and exercise masked signals.

