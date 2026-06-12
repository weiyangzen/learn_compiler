# Research: sources/newlib-cygwin/newlib/libc/machine/i386/machine/fastmath.h

## Purpose
This i386 machine math header redirects selected math function names to faster implementation symbols when the compiler and language mode allow it.

## Important APIs/data structures
Important APIs are declarations or macros for `atan2`, `exp`, `frexp`, `ldexp`, `log`, `log10`, `pow`, `tan`, and C99/non-strict variants such as `atan2f`, `expf`, `lrint`, `rint`, and long-double rounding names. `__U_L_PREFIX__` stringizes `__USER_LABEL_PREFIX__` for asm symbol binding.

## Control flow
Preprocessor flow chooses a GNU C asm-label declaration path for conforming C compilers, exposing public names as aliases for `_f_*` implementation symbols. The fallback path declares `_f_*` functions with `EXFUN` and maps public names through macros.

## Dependencies
It depends on GCC extensions for `__asm__` labels in the primary path, on strict-ANSI/C99 feature macros for float variants, and on the surrounding newlib headers defining `EXFUN` in the fallback path.

## Integration points
It integrates with machine math libraries that provide `_f_*` symbols. Including this header can redirect ordinary math calls at compile time, so it sits between public math headers and target-specific fast implementations.

## Risks
Risks include symbol-prefix mismatches, declarations that diverge from standard prototypes, feature-test macro surprises, and macro fallback bugs that can affect user code names directly.

## Test/build signals
Build signals are successful compilation in GCC and non-GCC preprocessing modes, link tests resolving `_f_*` symbols, and math conformance tests confirming redirected functions preserve expected semantics.
