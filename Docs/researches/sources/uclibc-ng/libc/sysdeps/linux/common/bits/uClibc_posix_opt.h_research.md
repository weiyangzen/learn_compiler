# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/uClibc_posix_opt.h
## Purpose
Publishes uClibc feature-test results for POSIX option macros.

## Important APIs/Data Structures
The data surface is a set of `_POSIX_*` and `_XOPEN_*` availability macros derived from uClibc configuration.
Notable symbols/macros detected in this file:
- `_BITS_UCLIBC_POSIX_OPT_H`
- `_POSIX_THREAD_PROCESS_SHARED`
- `_POSIX_CLOCK_SELECTION`
- `_POSIX_THREAD_PRIO_INHERIT`
- `_POSIX_THREAD_PRIO_PROTECT`
- `_POSIX_POLL`
- `_POSIX_SELECT`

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
