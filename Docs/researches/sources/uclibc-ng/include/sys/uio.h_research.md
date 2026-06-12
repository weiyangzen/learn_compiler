# Research: sources/uclibc-ng/include/sys/uio.h

## Purpose

`sources/uclibc-ng/include/sys/uio.h declares readv`, `writev`, `and optional positional/vector variants around struct iovec`. In this subset it should be read as part of the scatter/gather I/O API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_UIO_H 1`

Exported or inline callable declarations include:
- `extern ssize_t readv (int __fd, const struct iovec *__iovec, int __count);`
- `extern ssize_t writev (int __fd, const struct iovec *__iovec, int __count);`
- `extern ssize_t preadv (int __fd, const struct iovec *__iovec, int __count, __off64_t __offset) __wur;`
- `extern ssize_t pwritev (int __fd, const struct iovec *__iovec, int __count, __off64_t __offset) __wur;`
- `extern ssize_t process_vm_readv (pid_t __pid, const struct iovec *__lvec, unsigned long int __liovcnt, const struct iovec *__rvec, unsigned long int __riovcnt, unsigned long int __`
- `extern ssize_t process_vm_writev (pid_t __pid, const struct iovec *__lvec, unsigned long int __liovcnt, const struct iovec *__rvec, unsigned long int __riovcnt, unsigned long int _`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_UIO_H)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_GNU`, `__USE_MISC` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/types.h>`, `#include <bits/uio.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

Sockets and file I/O code use it for vectorized reads/writes; `sys/socket.h` also includes it.

## Risks

The `iovec` layout and count parameter limits must match kernel ABI.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/uio.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
