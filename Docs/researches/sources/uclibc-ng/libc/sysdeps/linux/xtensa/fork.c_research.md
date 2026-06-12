# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/fork.c

## Purpose

Provides a non-native-thread Xtensa `fork` implementation via the Linux `clone` syscall.

## Important APIs/Data Structures

Defines `fork`, aliases it to hidden `__libc_fork`, and uses `INLINE_SYSCALL(clone, ...)` with `SIGCHLD`. Cancellation macros wrap the syscall path.

## Control Flow

The wrapper issues clone with fork-like flags and a null child stack/TLS/tid configuration, then returns the kernel result directly through libc syscall handling.

## Dependencies

Depends on `<sys/syscall.h>`, `<unistd.h>`, `<signal.h>`, `<cancel.h>`, and `__NR_clone`.

## Integration Points

Integrated only when `UCLIBC_HAS_THREADS_NATIVE` is not enabled, avoiding conflict with thread-aware fork machinery.

## Risks

Using the simple clone path in a threaded configuration would bypass required atfork/thread state handling, which is why the makefile conditions matter.

## Test/Build Signals

Build signals are conditional inclusion from `Makefile.arch`; runtime signal is ordinary fork behavior in non-native-thread builds.
