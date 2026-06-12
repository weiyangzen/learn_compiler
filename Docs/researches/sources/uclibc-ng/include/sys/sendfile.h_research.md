# Research: sources/uclibc-ng/include/sys/sendfile.h

## Purpose

`sources/uclibc-ng/include/sys/sendfile.h` declares kernel-assisted file-to-fd transfer functions when enabled. In this subset it should be read as part of the sendfile API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SENDFILE_H 1`

Exported or inline callable declarations include:
- `extern ssize_t sendfile (int __out_fd, int __in_fd, off_t *__offset, size_t __count) __THROW;`
- `extern ssize_t __REDIRECT_NTH (sendfile, (int __out_fd, int __in_fd, __off64_t *__offset, size_t __count), sendfile64);`
- `extern ssize_t sendfile64 (int __out_fd, int __in_fd, __off64_t *__offset, size_t __count) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SENDFILE_H`), preventing duplicate declarations in large include graphs. Feature-test branches such as `__USE_LARGEFILE64` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/types.h>`.

## Integration Points

Servers use it to move file data to sockets without user-space copying.

## Risks

Offset width and large-file aliases are the main ABI risk.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/sendfile.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
