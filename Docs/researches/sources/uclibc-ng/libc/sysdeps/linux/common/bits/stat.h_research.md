# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/stat.h
## Purpose
Defines the Linux/uClibc `struct stat`, `struct stat64`, mode bit masks, and file type predicates used by stat-family APIs.

## Important APIs/Data Structures
The important ABI objects are `struct stat`, `optional struct stat64`, `S_IF* mode constants`, `S_IS*` predicates, and permission/sticky-bit masks.
Notable symbols/macros detected in this file:
- `stat`
- `timespec`
- `stat64`
- `_STAT_VER_LINUX_OLD`
- `_STAT_VER_KERNEL`
- `_STAT_VER_SVR4`
- `_STAT_VER_LINUX`
- `_STAT_VER`
- `_MKNOD_VER_LINUX`
- `_MKNOD_VER_SVR4`
- `_MKNOD_VER`
- `st_atime`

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
- ABI tests should validate structure sizes, field offsets, and large-file variants against installed headers and kernel results.
