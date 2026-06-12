# Research: sources/newlib-cygwin/newlib/libc/include/sys/resource.h

## Purpose
This header declares the minimal resource-usage interface for Newlib targets. It exposes `getrusage` and the `struct rusage` time fields used to report CPU time consumed by a process, children, or GNU-visible thread selection.

## Important APIs/Data Structures
It defines `RUSAGE_SELF`, `RUSAGE_CHILDREN`, and under GNU visibility `RUSAGE_THREAD`. `struct rusage` contains `ru_utime` and `ru_stime` as `struct timeval`. The public function is `int getrusage(int, struct rusage *)`.

## Control Flow
There is no runtime implementation here. Compile-time control exposes `RUSAGE_THREAD` only when `__GNU_VISIBLE` is true.

## Dependencies
It includes `sys/time.h` for `struct timeval` and feature visibility macros. C++ linkage guards wrap declarations.

## Integration Points
Process accounting code, POSIX compatibility tests, shells, and runtime libraries consume this header to query CPU usage. The implementation must map the `who` selector constants to target-specific accounting.

## Risks
The structure is intentionally minimal compared with BSD/Linux `struct rusage`; code expecting memory, page fault, or context-switch fields will not compile. GNU-only `RUSAGE_THREAD` availability depends on feature macros.

## Test/Build Signals
Compile tests should check strict POSIX and GNU modes. Runtime tests should call `getrusage(RUSAGE_SELF, ...)`, verify nonnegative timeval fields, and confirm unsupported selectors return errors consistently.
