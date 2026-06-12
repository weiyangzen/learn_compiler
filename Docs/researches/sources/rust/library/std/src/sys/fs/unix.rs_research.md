# Research: sources/rust/library/std/src/sys/fs/unix.rs

## Purpose
This file implements the main Unix and WASI filesystem backend for `std`. It maps `std::fs` internals onto libc syscalls, handles many target-specific ABI differences, and provides file, metadata, permissions, directory iteration, copy, ownership, special-file, and recursive removal behavior.

## Important APIs and Data Structures
- `File(FileDesc)` wraps the lower-level descriptor implementation from `sys/fd/unix.rs`.
- `FileAttr` wraps `stat64`, with optional Linux GNU `statx` extra fields for creation time and 64-bit timestamps on 32-bit targets.
- `ReadDir`, `InnerReadDir`, `DirStream`, and `DirEntry` represent directory streams and entries.
- `OpenOptions` stores generic booleans, `custom_flags`, and creation `mode`.
- `FilePermissions`, `FileTimes`, `FileType`, `DirBuilder`, and `Mode` implement metadata and debug surfaces.
- `CachedFileMetadata` wraps a file and metadata pair for optimized copy behavior.
- The nested `remove_dir_impl` module provides either a common fallback or an openat/unlinkat-based race-resistant recursive removal implementation.

## Control Flow
Path-taking functions accept C strings after conversion by `fs/mod.rs`. File open builds `O_CLOEXEC`, access, creation, custom flag, and mode values before calling `open64`. Metadata first tries `statx` on Linux GNU where available, caches availability atomically, and falls back to `stat64`, `lstat64`, `fstat64`, or `fstatat64`. Directory iteration uses `readdir` on modern target sets, copies names where libc storage is unstable, skips `.` and `..`, and falls back to `readdir_r` on older target sets.

File I/O delegates to `FileDesc`; seek uses `lseek64`, truncate uses `ftruncate64`, sync uses platform-specific `fsync`, `fdatasync`, or Apple `F_FULLFSYNC`. Locks use `flock` on most Unix targets and `fcntl` locks on Solaris, with unsupported errors elsewhere. Time setting uses Apple `setattrlist`, Android weak `utimensat`/`futimens`, Linux 32-bit weak 64-bit time functions, or `utimensat`/`futimens`. Copy opens source and destination with metadata-aware permission handling, and Apple first attempts clonefile before falling back to `fcopyfile`. Recursive removal uses openat nofollow traversal where supported.

## Dependencies
The backend depends heavily on `libc`, `FileDesc`, path C-string helpers, `SystemTime`, errno conversion through `cvt` and `cvt_r`, target-specific weak syscalls, and public Unix/WASI prelude traits. It reuses `common::exists` and sometimes `common::remove_dir_all`.

## Integration Points
`fs/mod.rs` selects this module for Unix family targets and WASI. It re-exports extra Unix functions such as `chown`, `fchown`, `lchown`, `mkfifo`, and `chroot` where available. `unix/dir.rs` plugs in descriptor-relative `Dir` support for targets with openat support.

## Risks
The file has a very large cfg surface, so platform regressions can occur from missing imports, wrong struct fields, or syscall availability changes. Unsafe directory entry handling is delicate because `dirent` layouts include flexible names. `statx` availability caching must distinguish unsupported kernels from ordinary syscall errors. Recursive removal must avoid following symlinks and must tolerate concurrent deletion. Time APIs risk overflow or unsupported timestamp ranges.

## Test and Build Signals
The companion `unix/tests.rs` checks permission debug formatting. Broader std filesystem tests cover open options, symlinks, copy, metadata, directory iteration, locks, permissions, times, and recursive removal. Cross-target build coverage is essential because many branches compile only on specific OS/libc combinations.
