# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/unix/sysv/linux/creat.c

## Purpose
- Cancellable wrapper for `creat`, with fallback through `__open` when the architecture lacks a dedicated `creat` syscall.

## Important APIs/Data Structures
- Defines `creat(const char *, mode_t)`, `CANCELLABLE_SYSCALL`, and `lt_libc_hidden(creat)`.

## Control Flow
- Uses `_syscall2` for `__NR_creat`; otherwise maps to `__open(file, O_WRONLY|O_CREAT|O_TRUNC, mode)`, then exposes cancellation wrapper.

## Dependencies
- Depends on `<fcntl.h>`, `<sys/types.h>`, `<cancel.h>`, syscall macros, and the libc open implementation.

## Integration Points
- Supplies POSIX file creation as a pthread cancellation point consistent with libc file-opening APIs.

## Risks
- Fallback must match `creat` truncation and mode semantics; cancellation behavior should remain consistent across syscall and open paths.

## Test/Build Signals
- Signals include file creation/truncation tests, cancellation around blocking filesystem cases, and builds on architectures with and without `__NR_creat`.
