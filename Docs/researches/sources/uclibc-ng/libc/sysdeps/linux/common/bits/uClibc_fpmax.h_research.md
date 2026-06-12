# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/uClibc_fpmax.h
## Purpose
Selects the widest floating-point type supported by the build for printf/scanf conversion internals.

## Important APIs/Data Structures
The central abstraction is `__fpmax_t`, mapped conditionally to `long double` or `double` depending on configuration.
Notable symbols/macros detected in this file:
- `__fpmax_t`
- `_UCLIBC_FPMAX_H`
- `FPMAX_TYPE`
- `FPMAX_MANT_DIG`
- `FPMAX_DIG`
- `FPMAX_EPSILON`
- `FPMAX_MIN_EXP`
- `FPMAX_MIN`
- `FPMAX_MIN_10_EXP`
- `FPMAX_MAX_EXP`
- `FPMAX_MAX`
- `FPMAX_MAX_10_EXP`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `features.h`
- `float.h`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
