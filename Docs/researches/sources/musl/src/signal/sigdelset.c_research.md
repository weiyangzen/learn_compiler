# Research: sources/musl/src/signal/sigdelset.c

## Purpose

This file removes one signal bit from a sigset_t after validating the signal number.

## Important APIs/Data Structures

Exported or file-local functions visible in this source include: `sigdelset()`.

## Control Flow

The function validates signal numbers where membership of one signal is requested, maps signal numbers onto bit positions in the sigset_t storage, and performs simple bitwise set, clear, test, union, or intersection operations. Whole-set functions operate over the fixed internal word array.

## Dependencies

Included headers: `<signal.h>`, `<errno.h>`.

Behavior depends on errno/error propagation.

## Integration Points

Symbols such as `sigdelset` integrate this file with the process/thread signal API, sigset_t manipulation helpers, architecture restorer trampolines, and kernel rt_signal syscalls.

## Risks

- Kernel ABI argument order, structure size, and errno mapping must stay correct for supported architectures and time-size variants.

- Signal masks, restorer trampolines, and async interruption semantics are sensitive to races and reserved signal bits.

## Test/Build Signals

- Build signal: `sources/musl/src/signal/sigdelset.c` should compile or assemble for its target configuration with the included headers and expected musl internal declarations.

- Runtime signal: signal delivery, sigset operations, waits, restorer paths, and legacy wrappers match POSIX behavior under blocked, pending, ignored, and handled signals.
