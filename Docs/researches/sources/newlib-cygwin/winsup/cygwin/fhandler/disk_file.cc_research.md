# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/disk_file.cc

## Purpose
`disk_file.cc` is the main Cygwin file-handler implementation for real filesystem files and directories. It maps POSIX file operations onto Windows NT file, volume, security, extended attribute, sparse-file, hard-link, timestamp, directory enumeration, and Linux-style filesystem flag APIs. The file also supplies shared `fhandler_base` helpers used by other filesystem-backed handlers for `stat`, `statvfs`, and timestamp updates.

## Important APIs/Data Structures
- `fhandler_disk_file` implements `open`, `close`, `fcntl`, `dup`, `fixup_after_fork`, `pread`, `pwrite`, `mkdir`, `rmdir`, `opendir`, `readdir`, `telldir`, `seekdir`, `rewinddir`, `closedir`, `fchmod`, `fchown`, `facl`, `fgetxattr`, `fsetxattr`, `fadvise`, `fallocate`, `link`, `utimens`, and `ioctl`.
- `fhandler_base::fstat_fs`, `fstat_by_handle`, `fstat_by_name`, `fstat_by_nfs_ea`, `fstat_helper`, `fstatvfs_by_handle`, and `utimens_fs` provide reusable filesystem metadata behavior.
- `path_conv::isgood_inode` and `path_conv::get_ino_by_handle` decide whether NT file IDs can be trusted as POSIX inode numbers.
- `__DIR_mounts` tracks mount points, `/proc`, `/dev`, and cygdrive entries that should be synthesized into directory reads when not backed by real child directories.
- `__DIR_cache` overlays `DIR->__handle` to store the directory query buffer, mount state, and cache cursor.
- `fs_ioc_getflags` and `fs_ioc_setflags` translate Linux `FS_IOC_GETFLAGS` and `FS_IOC_SETFLAGS` into DOS attributes, sparse/compressed/encrypted controls, and NTFS case-sensitive directory flags.

## Control Flow
Metadata requests start in `fhandler_disk_file::fstat`, which delegates to `fstat_fs`. If a usable stat handle exists, the handler prefers NFS extended attributes for NFS paths, direct handle queries for normal files, and then falls back to name-based lookup. If no handle is open, it temporarily opens the path with progressively weaker access and finally uses `fstat_by_name`. `fstat_helper` then normalizes NT timestamps, file size, allocation size, link count, inode, file type, executable bits, ACL-derived permissions, readonly attributes, special-file device numbers, and umask effects into `struct stat`.

Open and lifecycle control are thin wrappers around base filesystem open/close. `open_fs` rejects writing to directories, calls `fhandler_base::open`, refreshes newly created file information, and caches a trusted inode. `close` releases the extra pread/pwrite handle. `dup` duplicates that handle when present, while `fixup_after_fork` discards it and clears mandatory-locking state.

`pread` and `pwrite` prefer an atomic NT positioned I/O path in binary mode when mandatory locking is not active. On first use they reopen the file into `prw_handle`; asynchronous calls choose an async-compatible handle. Text mode and mandatory-lock cases fall back to saving the current offset, seeking, performing regular I/O, and restoring the offset. `pwrite` also opportunistically marks files sparse before large writes beyond EOF when the mount supports sparse files.

Allocation control is split by operation. `fallocate` validates mode, writable access, and directory state, then dispatches to allocate/truncate, punch-hole, or zero-range helpers. These helpers use `FileEndOfFileInformation`, `FileAllocationInformation`, `FSCTL_SET_SPARSE`, `FSCTL_SET_ZERO_DATA`, `FSCTL_QUERY_ALLOCATED_RANGES`, and positioned zero writes to approximate Linux fallocate semantics on NT filesystems.

Directory traversal opens the directory, chooses a suitable NT directory information class, allocates the `DIR` backing buffers, and initializes mount tracking. `readdir` caches `NtQueryDirectoryFile` results, handles filesystems with or without reliable file IDs, synthesizes missing mount entries, fills missing `.` and `..`, detects NT reparse symlinks and Cygwin `.lnk` special files, and assigns `d_type` and `d_ino` where possible.

## Dependencies
- NT native APIs including `NtOpenFile`, `NtCreateFile`, `NtQueryInformationFile`, `NtSetInformationFile`, `NtQueryDirectoryFile`, `NtQueryVolumeInformationFile`, `NtFsControlFile`, `NtSetEaFile`, and `NtClose`.
- Win32 filesystem APIs for encryption/decryption and volume/device controls.
- Cygwin path conversion, mount table, device, ACL/security descriptor, LDAP UID/GID mapping, NFS attribute, extended attribute, cygheap, dtable, pinfo, and temporary buffer helpers.
- POSIX-facing structures and constants from `dirent`, `stat`, `statvfs`, `acl`, `aio`, `fcntl`, and `cygwin/fs.h`.

## Integration Points
- This handler is the default implementation for regular disk paths and directories resolved through `path_conv`.
- `fhandler_fifo` and `fhandler_mqueue` reuse disk-file behavior for backing-file metadata and virtual-stat support.
- Directory enumeration integrates real NT directory entries with Cygwin mount-table virtual entries.
- Security operations bridge POSIX `chmod`, `chown`, ACL, and xattr APIs into Windows security descriptors, DOS attributes, NFS EAs, and Cygwin special-file conventions.
- Linux-compatible ioctls expose file attribute operations to applications expecting `FS_IOC_GETFLAGS` and `FS_IOC_SETFLAGS`.

## Risks
- Inode trust varies by filesystem, remote provider, Samba version, and NFS behavior; mistakes can break hard-link identity or directory-entry consistency.
- The pread/pwrite extra-handle strategy is explicitly a compromise and can diverge from permission changes made after open.
- Directory enumeration contains many filesystem-specific fallbacks; unsupported or buggy NT information classes can silently change inode and symlink behavior.
- Sparse-file allocation and hole-zeroing depend on filesystem support and chunking logic; incorrect ranges risk data loss or unexpected disk allocation.
- ACL, DOS attribute, NFS EA, Samba, and MVFS special cases are tightly coupled and can report success differently from native Windows failures.

## Test/Build Signals
- Builds must provide the NT native, security, path, mount, NFS, LDAP, AIO, and filesystem ioctl definitions used here.
- Stat tests should cover local NTFS, remote filesystems, NFS, symlinks, special files, executable detection, unreadable files, and no-handle paths.
- Directory tests should verify synthesized mounts, `.` and `..`, `.lnk` special files, reparse points, NFS symlinks, `d_type`, and stable `d_ino` fallbacks.
- I/O tests should cover binary and text `pread`/`pwrite`, async AIO completion, fork/dup behavior, mandatory locking, and writes beyond EOF.
- Filesystem flag and allocation tests should cover sparse, compressed, encrypted, readonly, hidden, case-sensitive directory, punch-hole, zero-range, truncate, and keep-size modes.
