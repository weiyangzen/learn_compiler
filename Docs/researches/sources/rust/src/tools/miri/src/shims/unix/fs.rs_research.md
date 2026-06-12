# Research: sources/rust/src/tools/miri/src/shims/unix/fs.rs

## Purpose
`fs.rs` implements Unix filesystem and directory-stream shims for Miri. It maps guest libc filesystem calls to host filesystem operations while applying Miri's isolation policy, target ABI layouts, errno behavior, and metadata translation.

## Important APIs and Data Structures
`OpenDir` tracks a host `ReadDir`, synthetic `.` and `..` entries, and the most recently allocated guest `dirent` pointer. `DirTable` stores active directory streams by synthetic nonzero ids that stand in for `DIR*` values.

`DirEntry` holds a directory entry name, inode, and target `d_type`.

`UnixFileDescription for FileHandle` adds `pread`, `pwrite`, and `flock` support for host-backed regular files.

`EvalContextExt` provides filesystem operations: `open`, `lseek`, `unlink`, `symlink`, `stat`, `lstat`, `fstat`, `linux_statx`, `chmod`, `fchmod`, `rename`, `mkdir`, `rmdir`, `opendir`, `readdir`, `macos_readdir_r`, `closedir`, `ftruncate64`, `posix_fallocate`, `fsync`, `ffullsync_fd`, `fdatasync`, `sync_file_range`, `readlink`, `isatty`, `realpath`, and `mkstemp`.

`FileMetadata` is a target-facing metadata container that normalizes host metadata and synthetic descriptor metadata for `stat`, `fstat`, and `statx`.

## Control Flow
Host-backed `pread`/`pwrite` emulate positioned I/O with seek-read/write-seek, restoring the original cursor position after the operation. `flock` uses nonblocking host `try_lock` APIs because the interpreter must not block the host thread.

`open` decodes access, creation, append, truncation, close-on-exec, no-follow, and Linux `O_TMPFILE` behavior. It rejects unsupported flag bits, checks isolation, opens a host file, and inserts a `FileHandle` into Miri's fd table.

Metadata calls read a path or fd, enforce target OS expectations and isolation, acquire `FileMetadata`, and write named fields into target `stat` or `statx` structures. Missing host metadata is written as zero for legacy `stat`, while `statx` advertises only fields actually available.

Directory calls create synthetic `DIR*` ids, allocate target `dirent` buffers for `readdir`, free the previous entry on the next read or on `closedir`, and handle platform-specific field names such as FreeBSD `d_fileno`.

Mutation and sync calls mostly wrap `std::fs` or `std::fs::File` operations after isolation checks. `mkstemp` validates an `XXXXXX` suffix, generates random names, writes the modified template back to guest memory, and returns a new file fd.

## Dependencies
The file depends on host `std::fs`, `std::io`, host Unix permission extensions when available, Miri path conversion helpers, libc layout/constant lookup, fd table handling, isolation policy, random number generation, and time conversion helpers.

## Integration Points
`unix/foreign_items.rs`, `linux/foreign_items.rs`, and `freebsd/foreign_items.rs` dispatch libc filesystem symbols into this file. `fd.rs` relies on the `FileHandle` `UnixFileDescription` implementation for positioned I/O and locking. `FileMetadata::from_fd_num` integrates with all `FileDescription` implementations that provide either host metadata or synthetic mode names.

## Risks
The implementation intentionally performs host filesystem effects, so isolation checks are critical. Some behaviors are approximate: `O_NOFOLLOW` on non-Unix hosts has a race, positioned I/O uses seek emulation, directory entries are host-derived, and unsupported file types fall back to regular-file mode in some cases. Target structure layouts vary by OS and ABI, so named-field writes must stay aligned with libc definitions. Directory entry allocations must be freed on stream advancement or close to avoid interpreter memory leaks.

## Test and Build Signals
Signals include filesystem Miri tests for open/read/write/stat/statx/readdir/mkstemp/readlink/realpath/isolation, plus target-specific tests for FreeBSD and Linux aliases. Build signals include availability of libc field names, constants, and host cfg-specific permission APIs.
