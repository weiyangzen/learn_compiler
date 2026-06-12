# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/statx.h
## Purpose
Exposes Linux `statx` result structures, timestamp layout, mask bits, attribute flags, and sync mode constants.

## Important APIs/Data Structures
The key APIs/data are `struct statx`, `struct statx_timestamp`, `STATX_* masks`, `and AT_STATX_*` modifiers.
Notable symbols/macros detected in this file:
- `statx_timestamp`
- `in`
- `statx`
- `STATX_TYPE`
- `STATX_MODE`
- `STATX_NLINK`
- `STATX_UID`
- `STATX_GID`
- `STATX_ATIME`
- `STATX_MTIME`
- `STATX_CTIME`
- `STATX_INO`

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
