# Research: sources/musl/src/misc/nftw.c

## Purpose
- Implements musl's `nftw` support for walk file trees with callbacks.
- Source shape: `.c` file with 142 lines and 2979 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `do_nftw`, `nftw`.
- Important macros/constants visible in the file: `dirfd`.
- Named structures referenced or defined: `struct history`, `struct stat`, `struct FTW`, `struct dirent`.
- Direct includes: `ftw.h`, `dirent.h`, `fcntl.h`, `sys/stat.h`, `errno.h`, `unistd.h`, `string.h`, `limits.h`, `pthread.h`.

## Control flow
- The routine implements a small POSIX/libc utility entry point, with argument checks and direct updates to output buffers, globals, or errno-visible state.
- Detected flow features: conditional branches, for-loops, while-loops, errno updates.
- Notable calls or callees in the body: `dirfd`, `strlen`, `lstat`, `stat`, `S_ISDIR`, `S_ISLNK`, `open`, `close`, `fn`, `fdopendir`, `readdir`, `closedir`, `strcpy`, `memcpy`, `pthread_setcancelstate`.

## Dependencies
- `ftw.h` is included directly by this source.
- `dirent.h` is included directly by this source.
- `fcntl.h` provides the public POSIX/C interfaces and constants referenced here.
- `sys/stat.h` provides the public POSIX/C interfaces and constants referenced here.
- `errno.h` provides the public POSIX/C interfaces and constants referenced here.
- `unistd.h` provides the public POSIX/C interfaces and constants referenced here.
- `string.h` provides the public POSIX/C interfaces and constants referenced here.
- `limits.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `pthread.h` is included directly by this source.
- Body-level dependencies/calls detected: `dirfd`, `strlen`, `lstat`, `stat`, `S_ISDIR`, `S_ISLNK`, `open`, `close`, `fn`, `fdopendir`, `readdir`, `closedir`, `strcpy`, `memcpy`, `pthread_setcancelstate`.

## Integration points
- Integrated as part of libc's miscellaneous POSIX/GNU/BSD surface; callers reach these symbols through standard headers or musl compatibility aliases.
- Symbol-level integration centers on `do_nftw`, `nftw`.

## Risks
- These utility APIs often preserve historical POSIX/GNU edge cases; small behavior changes can be observable by portable test suites.
- The file writes or depends on errno-visible behavior, so failure paths need exact errno preservation.
- String or buffer operations require careful size accounting and NUL termination checks.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: use POSIX/GNU compatibility tests for documented edge cases, invalid inputs, global state, and errno behavior.
