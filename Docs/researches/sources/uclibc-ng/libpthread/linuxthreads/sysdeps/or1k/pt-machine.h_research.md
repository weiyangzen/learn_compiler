# Research: sources/uclibc-ng/libpthread/linuxthreads/sysdeps/or1k/pt-machine.h

## Purpose
Provides OpenRISC 1000 LinuxThreads atomic exchange and stack-frame helpers.

## Important APIs/Data Structures
Defines `OR1K_ATOMIC_XCHG`, declares/defines `testandset`, and defines `CURRENT_STACK_FRAME` via `stack_pointer()`.

## Control Flow
`testandset` uses the OR1K atomic exchange syscall/instruction path selected in the header. `stack_pointer()` returns the current stack address.

## Dependencies
Includes `<features.h>` and `<sys/syscall.h>`, relying on OR1K syscall/atomic support.

## Integration Points
Used by generic spinlock fallback and stack-based current-thread detection.

## Risks
Atomic exchange support is platform-dependent. If unavailable or incorrectly declared, locks degrade into unsafe behavior.

## Test/Build Signals
OR1K builds should run mutex/spinlock contention and thread creation tests, especially on kernels with the expected atomic exchange support.
