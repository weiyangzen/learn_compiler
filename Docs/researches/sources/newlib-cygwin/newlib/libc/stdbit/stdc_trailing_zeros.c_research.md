# Research: sources/newlib-cygwin/newlib/libc/stdbit/stdc_trailing_zeros.c

## Purpose
This file implements the C23 `<stdbit.h>` `trailing zeros` operation for unsigned char, unsigned short, unsigned int, unsigned long, and unsigned long long entry points. It provides type-specific exported helpers that the public generic macros or declarations can dispatch to.

## Important APIs/Data Structures
The exported functions are `stdc_trailing_zeros_uc`, `stdc_trailing_zeros_us`, `stdc_trailing_zeros_ui`, `stdc_trailing_zeros_ul`, `stdc_trailing_zeros_ull`. The file includes `assert.h`, `limits.h`, `stdbit.h`, `stdbit_internal.h` and relies on `__builtin_ctz`, `__builtin_ctzl`, `__builtin_ctzll` plus width/limit constants `UCHAR_WIDTH`, `UINT_WIDTH`, `ULLONG_WIDTH`, `ULONG_WIDTH`, `USHRT_WIDTH`. There are no persistent data structures; all state is the unsigned argument and the computed bit count/index.

## Control Flow
Narrow overloads OR in a width sentinel before `ctz`; wider overloads special-case zero and use the matching trailing-zero builtin. The overloads are independent, straight-line functions with only the guard branches needed for values that would make compiler bit-count builtins undefined.

## Dependencies
The implementation depends on `<stdbit.h>` for public declarations, `<limits.h>` for type widths and maxima, and `stdbit_internal.h` for internal consistency checks/macros shared by the stdbit family. Compiler support for GCC/Clang-style `__builtin_clz*` or `__builtin_ctz*` is part of the contract.

## Integration Points
These helpers integrate with Newlib's stdbit implementation as the concrete width-specific functions behind standard names such as `stdc_trailing_zeros`. Callers should see the C23 behavior through `<stdbit.h>` rather than using the compiler builtins directly.

## Risks
The sentinel or zero guard is required because `ctz(0)` is undefined and because narrow integer promotions would otherwise expose host `int` width. Portability also depends on the target compiler reporting the same unsigned type widths that the `<limits.h>` macros describe.

## Test/Build Signals
Useful signals are successful compilation of this file in the stdbit library set, absence of builtin undefined-behavior warnings under sanitizer-style builds, and unit cases covering zero, all-ones, one-bit, alternating-bit, and top-bit values for every overload.
