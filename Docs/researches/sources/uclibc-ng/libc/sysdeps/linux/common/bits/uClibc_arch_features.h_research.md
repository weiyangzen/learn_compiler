# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/uClibc_arch_features.h
## Purpose
Declares default architecture capability toggles for generic uClibc code.

## Important APIs/Data Structures
The macros describe whether a port supplies mmap, pipe, deprecated syscalls, and other low-level features.
Notable symbols/macros detected in this file:
- `_BITS_UCLIBC_ARCH_FEATURES_H`
- `__UCLIBC_HAVE_ASM_SET_DIRECTIVE__`
- `__UCLIBC_HAVE_ASM_WEAK_DIRECTIVE__`
- `__UCLIBC_HAVE_SIGNED_ZERO__`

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
