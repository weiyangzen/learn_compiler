# Research: sources/uclibc-ng/include/limits.h

## Purpose
Supplies ISO C and POSIX limit macros while cooperating with GCC's own `<limits.h>` through `#include_next`.

## Important APIs/Data Structures
Defines `MB_LEN_MAX as 16 and`, `for non-GCC or old compiler paths`, `fundamental integer limits such as CHAR_BIT`, `SCHAR_MIN/MAX`, `INT_MIN/MAX`, `LONG_MIN/MAX`, `and optional C99 LLONG_*/ULLONG_MAX`.

## Control Flow
The header first protects uClibc additions, then either emits fallback limits or includes the compiler's limits header. It patches missing long-long constants for GCC and includes POSIX/XOPEN bit limit headers based on feature-test macros.

## Dependencies
Depends on `<features.h>`, `bits/wordsize.h`, `bits/posix1_lim.h`, `bits/posix2_lim.h`, `and bits/xopen_lim.h`.

## Integration Points
Used globally by C code and by libc internals needing standards-defined bounds.

## Risks
The `include_next` behavior is compiler-sensitive. Incorrect word-size assumptions would corrupt ABI-visible numeric limits.

## Test/Build Signals
Compile on GCC and non-GCC-like paths where possible; verify `MB_LEN_MAX`, `LONG_MAX`, `ULLONG_MAX`, and POSIX constants under matching feature macros.
