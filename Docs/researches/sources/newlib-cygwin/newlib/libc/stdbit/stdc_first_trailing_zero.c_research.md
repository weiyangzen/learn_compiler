# Research: sources/newlib-cygwin/newlib/libc/stdbit/stdc_first_trailing_zero.c

## Purpose
This file implements the C23 `<stdbit.h>` `first trailing zero` operation for unsigned char, unsigned short, unsigned int, unsigned long, and unsigned long long entry points. It provides type-specific exported helpers that the public generic macros or declarations can dispatch to.

## Important APIs/Data Structures
The exported functions are `stdc_first_trailing_zero_uc`, `stdc_first_trailing_zero_us`, `stdc_first_trailing_zero_ui`, `stdc_first_trailing_zero_ul`, `stdc_first_trailing_zero_ull`. The file includes `limits.h`, `stdbit.h`, `stdbit_internal.h` and relies on `__builtin_ctz`, `__builtin_ctzl`, `__builtin_ctzll` plus width/limit constants `UCHAR_MAX`, `USHRT_MAX`, `~0U`, `~0UL`, `~0ULL`. There are no persistent data structures; all state is the unsigned argument and the computed bit count/index.

## Control Flow
Each overload special-cases the all-ones value, then counts trailing zeros in the bitwise complement and returns a one-based bit index. The overloads are independent, straight-line functions with only the guard branches needed for values that would make compiler bit-count builtins undefined.

## Dependencies
The implementation depends on `<stdbit.h>` for public declarations, `<limits.h>` for type widths and maxima, and `stdbit_internal.h` for internal consistency checks/macros shared by the stdbit family. Compiler support for GCC/Clang-style `__builtin_clz*` or `__builtin_ctz*` is part of the contract.

## Integration Points
These helpers integrate with Newlib's stdbit implementation as the concrete width-specific functions behind standard names such as `stdc_first_trailing_zero`. Callers should see the C23 behavior through `<stdbit.h>` rather than using the compiler builtins directly.

## Risks
The all-ones guard is required because counting trailing zeros of zero is undefined for the compiler builtins. Portability also depends on the target compiler reporting the same unsigned type widths that the `<limits.h>` macros describe.

## Test/Build Signals
Useful signals are successful compilation of this file in the stdbit library set, absence of builtin undefined-behavior warnings under sanitizer-style builds, and unit cases covering zero, all-ones, one-bit, alternating-bit, and top-bit values for every overload.
