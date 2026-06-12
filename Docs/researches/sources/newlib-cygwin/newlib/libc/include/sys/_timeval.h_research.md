# Research: sources/newlib-cygwin/newlib/libc/include/sys/_timeval.h

## Purpose
This private system header centralizes the Newlib definition of `struct timeval` and the public `time_t`/`suseconds_t` typedef exposure needed by `gettimeofday`, `select`, timers, and related POSIX/BSD interfaces. It keeps the definition guarded so other C libraries and compatibility layers can include or predefine the same ABI shape without duplicate declarations.

## Important APIs/Data Structures
The main data structure is `struct timeval`, with `tv_sec` in seconds and `tv_usec` in signed microseconds. The header conditionally declares `suseconds_t` from `__suseconds_t` and `time_t` from `_TIME_T_`, using both glibc-style and BSD-style guard macros.

## Control Flow
All behavior is preprocessor control flow. It includes `sys/_types.h`, declares missing typedefs, and then emits `struct timeval` only if `_TIMEVAL_DEFINED` is not already set.

## Dependencies
It depends on `sys/_types.h` for `_TIME_T_` and `__suseconds_t`. It intentionally has no runtime dependencies.

## Integration Points
`sys/select.h`, `sys/time.h`, `sys/resource.h`, and compatibility code expecting MinGW/Newlib `_TIMEVAL_DEFINED` consume this header. The dual typedef guards integrate with BSD and glibc-compatible include orders.

## Risks
ABI risk is concentrated in the widths of `_TIME_T_` and `__suseconds_t`, which come from target configuration. Include-order bugs can appear if another header defines incompatible `time_t` or `struct timeval` before this one.

## Test/Build Signals
A useful build signal is successful compilation of translation units that include `sys/time.h`, `sys/select.h`, and `time.h` in different orders. ABI checks should confirm `sizeof(struct timeval)` and member offsets on 32-bit, 64-bit, Cygwin, and `_USE_LONG_TIME_T` configurations.
