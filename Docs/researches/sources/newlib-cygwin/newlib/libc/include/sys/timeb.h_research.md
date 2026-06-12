# Research: sources/newlib-cygwin/newlib/libc/include/sys/timeb.h

## Purpose
This header declares the historical Unix `ftime` interface and `struct timeb`. The comments note that Newlib declares the API but does not provide an implementation by default.

## Important APIs/Data Structures
It conditionally declares `time_t`, defines `struct timeb` with seconds, milliseconds, timezone minutes west, and daylight flag fields, and declares `extern int ftime(struct timeb *)`.

## Control Flow
The only control flow is compile-time typedef guarding and C++ linkage wrapping.

## Dependencies
It includes `_ansi.h` and `sys/_types.h` for `_TIME_T_`. The actual implementation, if any, is target-provided.

## Integration Points
Legacy applications using `ftime` include this header. It overlaps conceptually with `gettimeofday` but preserves older ABI/source compatibility.

## Risks
The API is obsolete and may be declared without a linked implementation in Newlib. Timezone and DST fields are historically ambiguous. Include order for `time_t` must respect the dual typedef guards.

## Test/Build Signals
Compile tests should verify `struct timeb` declaration and `time_t` guard behavior. Link/runtime tests should be target-specific because generic Newlib may not implement `ftime`.
