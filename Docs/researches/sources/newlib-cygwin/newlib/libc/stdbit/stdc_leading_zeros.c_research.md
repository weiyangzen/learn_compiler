# Research: sources/newlib-cygwin/newlib/libc/stdbit/stdc_leading_zeros.c

## Purpose
This file implements the C23 `<stdbit.h>` `leading zeros` operation for unsigned char, unsigned short, unsigned int, unsigned long, and unsigned long long entry points. It provides type-specific exported helpers that the public generic macros or declarations can dispatch to.

## Important APIs/Data Structures
The exported functions are `stdc_leading_zeros_uc`, `stdc_leading_zeros_us`, `stdc_leading_zeros_ui`, `stdc_leading_zeros_ul`, `stdc_leading_zeros_ull`. The file includes `assert.h`, `limits.h`, `stdbit.h`, `stdbit_internal.h` and relies on `__builtin_clz`, `__builtin_clzl`, `__builtin_clzll` plus width/limit constants `UCHAR_WIDTH`, `UINT_WIDTH`, `ULLONG_WIDTH`, `ULONG_WIDTH`, `USHRT_WIDTH`. There are no persistent data structures; all state is the unsigned argument and the computed bit count/index.

## Control Flow
Narrow overloads shift into an unsigned-int lane with a sentinel bit; wider overloads special-case zero and call the matching leading-zero builtin. The overloads are independent, straight-line functions with only the guard branches needed for values that would make compiler bit-count builtins undefined.

## Dependencies
The implementation depends on `<stdbit.h>` for public declarations, `<limits.h>` for type widths and maxima, and `stdbit_internal.h` for internal consistency checks/macros shared by the stdbit family. Compiler support for GCC/Clang-style `__builtin_clz*` or `__builtin_ctz*` is part of the contract.

## Integration Points
These helpers integrate with Newlib's stdbit implementation as the concrete width-specific functions behind standard names such as `stdc_leading_zeros`. Callers should see the C23 behavior through `<stdbit.h>` rather than using the compiler builtins directly.

## Risks
The zero guard and narrow-width sentinel avoid undefined behavior from `clz(0)` and from promotions that would otherwise count the wrong width. Portability also depends on the target compiler reporting the same unsigned type widths that the `<limits.h>` macros describe.

## Test/Build Signals
Useful signals are successful compilation of this file in the stdbit library set, absence of builtin undefined-behavior warnings under sanitizer-style builds, and unit cases covering zero, all-ones, one-bit, alternating-bit, and top-bit values for every overload.
