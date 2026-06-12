# Research: sources/uclibc-ng/libc/sysdeps/linux/common/__syscall_sigaction.c

## Purpose
Defines the legacy raw `sigaction` syscall wrapper for architectures without `rt_sigaction`.

## Important APIs/Data Structures
Exports `__syscall_sigaction(int, const struct sigaction *, struct sigaction *)` via `_syscall3` only when `__NR_rt_sigaction` is absent.

## Control Flow
No runtime branching; preprocessing chooses this legacy wrapper only for old signal ABI targets.

## Dependencies
Includes `<sys/syscall.h>` and `<signal.h>`.

## Integration Points
Fallback path for libc signal APIs on architectures/kernels lacking the realtime signal action syscall.

## Risks
Accidentally enabling both legacy and rt wrappers can duplicate or confuse signal implementation; legacy struct layout must match the kernel.

## Test/Build Signals
Build on a legacy-signal target and verify basic signal handler installation and retrieval.

