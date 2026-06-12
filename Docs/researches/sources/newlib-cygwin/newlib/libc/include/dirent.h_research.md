# Research: sources/newlib-cygwin/newlib/libc/include/dirent.h

## Purpose
This header declares directory stream APIs and feature-gated directory helpers for POSIX/BSD/GNU environments.

## Important APIs/data structures
It includes `sys/dirent.h` for `DIR` and `struct dirent`. Declared APIs include `opendir`, `fdopendir`, `readdir`, `readdir_r`, `rewinddir`, `closedir`, `alphasort`, `dirfd`, `fdclosedir`, `scandir`, `seekdir`, `telldir`, `scandirat`, `versionsort`, and POSIX.1-2024 `posix_getdents`.

## Control flow
There is no runtime flow in the header. Feature macros gate which declarations are visible.

## Dependencies
It includes `sys/cdefs.h` and `sys/dirent.h`; visibility depends on `__MISC_VISIBLE`, `__POSIX_VISIBLE`, `__XSI_VISIBLE`, `__BSD_VISIBLE`, `__GNU_VISIBLE`, `_LIBC`, and Cygwin guards.

## Integration points
Directory implementations in libc/posix or target-specific layers satisfy these prototypes. `_syslist.h` may map fallback directory calls on systems without native opendir.

## Risks
`readdir_r` remains exposed for older standards despite modern deprecation concerns. Cygwin guards hide some APIs when building inside Cygwin.

## Test/build signals
Tests should compile feature profiles and exercise open/read/rewind/close, fd-based directory opening, sorting helpers, and fallback getdents behavior where available.
