# Research: sources/newlib-cygwin/newlib/libc/stdbit/stdc_has_single_bit.c

## Purpose
This file implements the C23 `<stdbit.h>` `has single bit` operation for unsigned char, unsigned short, unsigned int, unsigned long, and unsigned long long entry points. It provides type-specific exported helpers that the public generic macros or declarations can dispatch to.

## Important APIs/Data Structures
The exported functions are `stdc_has_single_bit_uc`, `stdc_has_single_bit_us`, `stdc_has_single_bit_ui`, `stdc_has_single_bit_ul`, `stdc_has_single_bit_ull`. The file includes `stdbit.h`, `stdbool.h`, `stdbit_internal.h` and relies on none visible in this file plus width/limit constants none visible in this file. There are no persistent data structures; all state is the unsigned argument and the computed bit count/index.

## Control Flow
Each overload returns true only when the value is nonzero and `x & (x - 1)` clears the sole set bit to zero. The overloads are independent, straight-line functions with only the guard branches needed for values that would make compiler bit-count builtins undefined.

## Dependencies
The implementation depends on `<stdbit.h>` for public declarations, `<limits.h>` for type widths and maxima, and `stdbit_internal.h` for internal consistency checks/macros shared by the stdbit family. Compiler support for GCC/Clang-style `__builtin_clz*` or `__builtin_ctz*` is part of the contract.

## Integration Points
These helpers integrate with Newlib's stdbit implementation as the concrete width-specific functions behind standard names such as `stdc_has_single_bit`. Callers should see the C23 behavior through `<stdbit.h>` rather than using the compiler builtins directly.

## Risks
The expression depends on unsigned arithmetic and type promotion, but it avoids compiler builtins and has no zero-value undefined behavior. Portability also depends on the target compiler reporting the same unsigned type widths that the `<limits.h>` macros describe.

## Test/Build Signals
Useful signals are successful compilation of this file in the stdbit library set, absence of builtin undefined-behavior warnings under sanitizer-style builds, and unit cases covering zero, all-ones, one-bit, alternating-bit, and top-bit values for every overload.
