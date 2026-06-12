# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/base.cc

## Purpose

`fhandler/base.cc` implements the default behavior inherited by Cygwin fhandler classes. It provides common read/write/open/close/lseek/fcntl logic, text/binary translation, readahead buffering, access checks, descriptor duplication and inheritance fixups, generic stat/pathconf behavior, POSIX lock cleanup, default directory/terminal errors, and fallback implementations for metadata operations.

## Important APIs/Data Structures

- `fhandler_base` methods dominate the file: `open`, `open_with_arch`, `raw_read`, `raw_write`, `read`, `write`, `readv`, `writev`, `lseek`, `close`, `dup`, `fcntl`, `fstat`, `fstatvfs`, `fsync`, `fpathconf`, fork/exec fixups, and many default virtual methods.
- Readahead state lives in `ra.rabuf`, `ra.ralen`, `ra.raixget`, `ra.raixput`, and `ra.rabuflen`.
- `path_conv pc` stores the resolved path, device, attributes, binary mode, filesystem flags, and NT native path.
- `perfile_table` is an external per-file mode table set through `external.cc`.
- Archetype-related fields include `archetype` and `usecount`, coordinated with `dtable.cc`.
- `unique_id` supports POSIX and BSD lock cleanup.

## Control Flow

Open setup begins with `set_flags`, which chooses binary or text mode from explicit flags, per-file table defaults, path conversion mode, and inherited state. `open_with_arch` either opens the fhandler directly or uses/copies a shared archetype, then marks the path open, sets close-on-exec, and assigns a unique ID for real handles.

`open` builds NT object attributes from `path_conv`, computes access masks and options based on POSIX flags and query-open mode, handles `O_CREAT`, `O_EXCL`, `O_TMPFILE`, NFS extended attributes, reparse points, readonly mode mapping, ACL setup after file creation, and Linux-compatible `O_TRUNC` behavior that preserves alternate streams/EAs by opening then explicitly truncating. It finally stores the handle and open flags.

`raw_read` and `raw_write` wrap `NtReadFile` and `NtWriteFile`, translating NT status values to POSIX outcomes. EOF-like statuses become zero-length reads, write `EPIPE` raises `SIGPIPE`, and mmap no-reserve access violations can commit pages or raise `SIGBUS`.

`read` consumes readahead first, then performs CRLF-to-LF conversion in text mode and preserves a lookahead byte when a trailing `\r` is not followed by `\n`. `write` optionally marks files sparse after seeks beyond EOF, then either writes bytes directly or expands LF to CRLF in chunks for text mode. `readv` and `writev` coalesce multi-iovec operations through temporary buffers.

`lseek` handles `SEEK_SET`, `SEEK_CUR`, `SEEK_END`, `SEEK_DATA`, and `SEEK_HOLE`. Sparse-file data/hole support uses `FSCTL_QUERY_ALLOCATED_RANGES`, with fallback behavior when sparse information is unavailable. Readahead is accounted for in `SEEK_CUR`.

Close paths clean up locks, close handles, clear getdents state, and coordinate archetype usecount deletion. `dup` duplicates Windows handles unless the fhandler is handleless or archetype-backed. Fork/exec fixups duplicate inherited handles, clear locks that should not survive, reset getdents state, and honor close-on-exec.

Default virtual methods return POSIX errors for unsupported terminal, directory, xattr, allocation, link, and timestamp operations, while some metadata methods succeed or delegate to disk-file helpers for filesystem special paths.

## Dependencies

- Windows NT APIs: `NtCreateFile`, `NtReadFile`, `NtWriteFile`, `NtQueryInformationFile`, `NtSetInformationFile`, `NtFsControlFile`, `NtClose`, `NtOpenFile`, `DuplicateHandle`, `CloseHandle`, `FlushFileBuffers`, `SetHandleInformation`.
- Cygwin path/security: `path_conv`, `security.h`, ACL helpers, `set_created_file_access`, `check_file_access`, `check_registry_access`.
- Descriptor/archetype management: `dtable.h`, `cygheap->fdtab`.
- Signals and mmap: `raise(SIGPIPE)`, `raise(SIGBUS)`, `mmap_is_attached_or_noreserve`.
- Locking helpers: `del_my_locks`, `lock`, `mand_lock`, lock cleanup reasons.
- Filesystem constants and device classification from fhandler/path headers.

## Integration Points

- `dtable.cc` creates and stores fhandlers, calls `open_with_arch`, `dup`, and fork/exec fixup methods.
- `dir.cc` delegates default directory methods here unless a derived fhandler overrides them.
- `fcntl.cc` delegates non-dup commands to `fhandler_base::fcntl` or derived overrides.
- `exec` and spawn paths rely on close-on-exec and inheritance behavior implemented here.
- Derived fhandler classes inherit default unsupported behavior and override only device-specific operations.

## Risks

- Text-mode translation and readahead are marked not fully thread-safe and can affect seek/read consistency.
- `open` contains many filesystem-specific branches; regressions can affect ACL inheritance, NFS mode creation, symlink/reparse handling, `O_TMPFILE`, and truncation semantics.
- Sparse-file handling after lseek depends on filesystem support and correct attribute tracking.
- Archetype usecount and handle sharing must stay consistent with fdtable deletion to avoid leaks or premature closes.
- Default metadata methods sometimes succeed without doing anything, which is intentional for device-like fhandlers but can hide missing overrides.

## Test/Build Signals

- Build signals include agreement with `fhandler.h` class layout, path conversion APIs, NT wrapper declarations, and lock helper declarations.
- Runtime tests should cover binary/text read-write conversion, trailing CR readahead, raw read EOF cases, SIGPIPE on broken writes, `open` flag combinations, `O_CREAT`/`O_EXCL`, `O_TRUNC`, `O_TMPFILE`, ACL and readonly mode behavior, sparse seek data/hole, `dup`, close-on-exec, fork handle fixup, `fcntl` flags and locks, `fsync`, `fpathconf`, and default ENOTTY/ENOTDIR/ENOTSUP paths.
