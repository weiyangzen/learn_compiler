# Research: sources/newlib-cygwin/newlib/libc/include/stdint.h

## Purpose
This public header exposes C99 fixed-width integer typedefs, limit macros, and constant-expression macros.

## Important APIs/data structures
It provides least-width and fast-width typedefs, imports exact-width and pointer/max-width typedefs through `sys/_stdint.h`, and defines `INT*_MIN`, `INT*_MAX`, `UINT*_MAX`, `INTPTR_*`, `UINTPTR_MAX`, `INTMAX_*`, `UINTMAX_MAX`, `SIZE_MAX`, `PTRDIFF_*`, `SIG_ATOMIC_*`, `WCHAR_*`, `WINT_*`, and `INT*_C`/`UINT*_C` macros.

## Control flow
The header layers `machine/_default_types.h`, `sys/_intsup.h`, and `sys/_stdint.h`, then conditionally emits macros based on which internal typedefs and compiler limit macros are available.

## Dependencies
It includes `<machine/_default_types.h>`, `<sys/_intsup.h>`, and `<sys/_stdint.h>`.

## Integration points
Many public headers and user programs depend on these typedefs. `inttypes.h` and formatting constants rely on `sys/_intsup.h` decisions made here.

## Risks
Wrong type widths or limit suffixes create ABI and formatting bugs. The header must avoid duplicate typedefs when other headers already declared related names.

## Test/build signals
Compile-time assertions for sizes, signedness, min/max values, and constant macro types are the strongest signal. Tests should run across 32-bit, 64-bit, and unusual embedded targets.
