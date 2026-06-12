# Research: sources/uclibc-ng/libc/sysdeps/linux/common/fpu_control.h
## Purpose
Defines generic floating-point control word access placeholders for ports without architecture-specific FPU control.

## Important APIs/Data Structures
The visible API is the `_FPU_*` macro set and `fpu_control_t`, usually acting as a compatibility shim.
Notable symbols/macros detected in this file:
- `fpu_control_t`
- `_FPU_CONTROL_H`
- `_FPU_RESERVED`
- `_FPU_DEFAULT`
- `_FPU_GETCW`
- `_FPU_SETCW`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- No direct include dependencies are visible in this source; it is driven by macro inclusion context.

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
