# Research: sources/newlib-cygwin/newlib/libc/posix/nftw.c

## Purpose
`nftw.c` implements `nftw`, the POSIX file tree walk function, for fallback directory configurations.

## Important APIs/data structures
The public API is `int nftw(const char *path, int (*fn)(const char *, const struct stat *, int, struct FTW *), int fd_limit, int flags)`. Internal `struct history` tracks visited directory device/inode pairs, depth level, and base offset to detect cycles and support `FTW_MOUNT`. Static `do_nftw` performs recursion.

## Control flow
`nftw` validates `fd_limit` and path length, copies the path to a mutable buffer, disables thread cancellation when configured, and calls `do_nftw`. `do_nftw` stats or lstats the path, classifies it as file, directory, unreadable directory, symlink, dangling symlink, or stat failure, calls the user callback before or after recursion depending on `FTW_DEPTH`, checks history for cycles, opens readable directories, recurses over entries except `.` and `..`, restores the path buffer, and returns callback or error results.

## Dependencies
The file is compiled only when `HAVE_OPENDIR` is not defined. It includes `<ftw.h>`, `<dirent.h>`, `<sys/stat.h>`, `<errno.h>`, `<unistd.h>`, `<string.h>`, `<limits.h>`, `<pthread.h>`, and `../stdio/local.h` for cancellation support. It depends on `opendir`, `readdir`, `closedir`, `stat`, `lstat`, and `access`.

## Integration points
`ftw.c` delegates to this implementation. `glob.c` and other directory users share the same fallback directory primitives. The callback receives `struct FTW` level/base metadata computed here.

## Risks
Recursive traversal uses a fixed `PATH_MAX+1` buffer and mutates it in place. Deep directory trees can exhaust recursion stack, and `fd_limit` controls recursion into directories by decrementing for each open level. Cycle detection only tracks directories encountered in the current recursion chain. Cancellation handling is conditional and tied to stdio configuration.

## Test/build signals
Tests should cover files, directories, unreadable directories, symlinks with and without `FTW_PHYS`, dangling links, `FTW_DEPTH`, `FTW_MOUNT`, callback early returns, fd_limit zero, long paths, and cycle avoidance.
