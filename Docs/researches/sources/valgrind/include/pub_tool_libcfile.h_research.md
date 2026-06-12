# Research: sources/valgrind/include/pub_tool_libcfile.h

## Purpose

`pub_tool_libcfile.h` declares Valgrind's tool-facing file, directory, socket, and pathname wrappers. It offers kernel-oriented file operations without exposing libc's platform-specific structures directly.

## Important APIs and Data Structures

`struct vg_stat` is an impedance-matching stat structure with Valgrind-owned field names and normalized integer types. APIs include `VG_(mknod)`, `VG_(open)`, `VG_(fd_open)`, `VG_(close)`, `VG_(read)`, `VG_(write)`, `VG_(pipe)`, `VG_(lseek)`, `VG_(stat)`, `VG_(lstat)`, `VG_(fstat)`, `VG_(dup)`, `VG_(dup2)`, `VG_(rename)`, `VG_(unlink)`, `VG_(poll)`, `VG_(readlink)`, platform-gated `VG_(getdents64)`, `VG_(basename)`, `VG_(dirname)`, `VG_(tmpdir)`, and `VG_(get_startup_wd)`.

## Control Flow

Callers issue wrappers that return either `SysRes`, integer status, byte counts, or normalized path strings. The file distinguishes `VG_(open)` returning `SysRes` from `VG_(fd_open)`, which behaves like `open(2)` and returns an fd or `-1`.

## Dependencies

It includes `pub_tool_basics.h` and `pub_tool_vki.h` for kernel-interface types such as `vki_dirent64` and `vki_pollfd`. It depends on OS-specific syscall wrappers in the implementation.

## Integration Points

Tools use these wrappers for suppression files, output files, debug info, temporary files, child process support, and path diagnostics. `get_startup_wd` integrates with filename expansion and startup state.

## Risks

`vg_stat` is not interchangeable with `vki_stat` or libc `struct stat`. Return conventions differ across functions, so callers must handle `SysRes` and `Int` APIs correctly. `getdents64` is only declared for Linux and Solaris. `get_startup_wd` may return NULL if the startup working directory no longer exists.

## Test and Build Signals

Signals include file operation smoke tests, stat/lstat/fstat normalization across architectures, readlink truncation behavior, polling, directory iteration on supported OSes, temporary directory selection, and build coverage for vki types.
