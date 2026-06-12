# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/statfs.h
## Purpose
Defines filesystem status structures and legacy aliases consumed by `statfs`, `fstatfs`, and large-file variants.

## Important APIs/Data Structures
The central data structures are `struct statfs`, `struct statfs64`, `struct __kernel_fsid_t`, `and field-width conditionals around __USE_LARGEFILE64`.
Notable symbols/macros detected in this file:
- `statfs`
- `statfs64`
- `_STATFS_F_NAMELEN`
- `_STATFS_F_FRSIZE`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `bits/types.h`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- ABI tests should validate structure sizes, field offsets, and large-file variants against installed headers and kernel results.
