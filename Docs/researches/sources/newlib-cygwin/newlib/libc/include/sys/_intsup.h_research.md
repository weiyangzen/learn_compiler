# Research: sources/newlib-cygwin/newlib/libc/include/sys/_intsup.h

## Purpose
This helper derives integer printf/constant suffix support macros for `<stdint.h>` and related headers.

## Important APIs/data structures
It defines `__STDINT_EXP`, pointer-width equivalence markers such as `_INTPTR_EQ_LONG`, `_INTPTR_EQ_LONGLONG`, `_INTPTR_EQ_INT`, and length modifier fragments `__INT8`, `__INT16`, `__INT32`, `__INT64`, `__FAST*`, and `__LEAST*`.

## Control flow
The header temporarily redefines tokens like `signed`, `unsigned`, `char`, `short`, `int`, and `long` into rank values so compiler `__INT*_TYPE__` macros can be compared numerically. It restores the macros afterward with `#pragma pop_macro`.

## Dependencies
It includes `<sys/features.h>` and conditionally `<limits.h>` for older GCC versions.

## Integration points
`stdint.h` includes this file to support limit and constant macros; `inttypes.h` can use the length modifier fragments for format macros.

## Risks
The token-redefinition technique is delicate and compiler-specific. Unsupported integer base types trigger explicit errors for `intptr_t` or `int32_t` detection.

## Test/build signals
Preprocessor tests should confirm correct length modifier macros for every target. Formatting tests using `printf`/`scanf` macros from `inttypes.h` validate downstream behavior.
