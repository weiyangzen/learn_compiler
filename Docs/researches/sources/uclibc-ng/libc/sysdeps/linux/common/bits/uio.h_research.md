# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/uio.h
## Purpose
Defines scatter/gather I/O vector layout and limits for `<sys/uio.h>`.

## Important APIs/Data Structures
The principal ABI structure is `struct iovec` with `iov_base` and `iov_len`, plus `UIO_MAXIOV`/`IOV_MAX` constants.
Notable symbols/macros detected in this file:
- `iovec`
- `_BITS_UIO_H`
- `UIO_MAXIOV`
- `UIO_FASTIOV`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `sys/types.h`

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
