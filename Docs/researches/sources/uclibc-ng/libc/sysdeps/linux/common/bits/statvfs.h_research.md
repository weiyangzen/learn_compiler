# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/statvfs.h
## Purpose
Defines POSIX `statvfs` and `statvfs64` filesystem accounting structures.

## Important APIs/Data Structures
The ABI structures include block counts, file counts, filesystem id, flags, and name-size fields used by `<sys/statvfs.h>`.
Notable symbols/macros detected in this file:
- `statvfs`
- `statvfs64`
- `_STATVFSBUF_F_UNUSED`
- `ST_RDONLY`
- `ST_NOSUID`
- `ST_NODEV`
- `ST_NOEXEC`
- `ST_SYNCHRONOUS`
- `ST_MANDLOCK`
- `ST_WRITE`
- `ST_APPEND`
- `ST_IMMUTABLE`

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
