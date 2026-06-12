# Research: sources/uclibc-ng/include/fcntl.h

## Purpose
`fcntl.h declares file-control`, `opening`, `advisory`, `allocation`, `and Linux-specific file-handle interfaces. It also exposes the O_*`, `F_*`, `FD_*`, `AT_*`, lock, and fallocate constants needed by POSIX and GNU callers.

## Important APIs/data structures
Key APIs include `fcntl/fcntl64`, `open/open64`, `openat/openat64`, `creat/creat64`, `lockf/lockf64`, `posix_fadvise/posix_fadvise64`, `posix_fallocate/posix_fallocate64`, `fallocate/fallocate64`, `name_to_handle_at`, `and open_by_handle_at. Important structures are GNU struct file_handle and struct f_owner_ex; enum __pid_type supports F_GETOWN_EX and F_SETOWN_EX`.

## Control flow
The header first imports target constants from `<bits/fcntl.h>`, `then conditionally exposes additional constants and prototypes according to feature macros. Large-file handling redirects unsuffixed names to *64 variants when __USE_FILE_OFFSET64 is active. open`, `fcntl`, `and related functions are cancellation points and are intentionally not marked __THROW`.

## Dependencies
It depends on `<features.h>`, `<bits/fcntl.h>`, `and under X/Open mode <sys/stat.h>. Advanced realtime and Linux-specific APIs are gated by __UCLIBC_HAS_ADVANCED_REALTIME__`, `__UCLIBC_LINUX_SPECIFIC__`, `__USE_GNU`, `and _LIBC`.

## Integration points
This header is central to filesystem, descriptor, locking, and dynamic loader code. Internal libc builds use hidden no-cancel variants such as `__fcntl_nocancel`, `__open_nocancel`, `and __open2_nocancel`.

## Risks
The large-file redirection matrix is easy to break, especially on 32-bit targets. Some `AT_*` values overlap by design depending on syscall context. Exposing Linux-specific APIs without the right feature gates can create portability regressions.

## Test/build signals
Compile tests should cover POSIX, X/Open, GNU, large-file, and internal `_LIBC configurations. Runtime tests should exercise open/openat`, `fcntl locks`, `lockf`, file allocation when enabled, and 32-bit large-file ABI redirection.
