# Research: sources/newlib-cygwin/winsup/cygwin/syscalls.cc

## Purpose

This file is a major Cygwin POSIX syscall adaptation layer. It exposes many libc/POSIX entry points and maps them onto Cygwin's descriptor table, `fhandler` objects, process table, security token model, NT native APIs, and Win32 process/filesystem behavior.

The implementation covers descriptor lifecycle, file I/O, unlink/rename semantics, stat/access/chmod/chown, process identity and groups, text/binary mode, allocation/truncation, filesystem statistics, utmp/utmpx, popen/pclose, `*at` wrappers, pipes, and compatibility aliases.

## Important APIs and Data Structures

- Descriptor APIs: `close_all_files`, `close_range`, `dup`, `dup2`, `dup3`, `open`, `close`, `posix_close`, `read`, `readv`, `pread`, `write`, `writev`, `pwrite`, `lseek`, `isatty`, `_get_osfhandle`.
- File metadata and permissions: `stat`, `lstat`, `fstat`, `stat_worker`, `access`, `euidaccess`, `chmod`, `fchmod`, `chown`, `lchown`, `fchown`, `umask`, `mknod`, `mkfifo`.
- File deletion and rename helpers: `unlink_nt`, `try_to_bin`, `check_dir_not_empty`, `_unlink_nt_post_dir_check`, `unlink`, `remove`, `rename2`, `rename`, `renameat`, `renameat2`.
- Filesystem and storage APIs: `fsync`, `sync`, `sync_worker`, `fallocate`, `posix_fallocate`, `ftruncate`, `truncate`, `fstatvfs`, `statvfs`, `fstatfs`, `statfs`.
- Process/session APIs: `getpid`, `getppid`, `setsid`, `getsid`, `setpgid`, `getpgid`, `setpgrp`, `getpgrp`, `setpriority`, `getpriority`, `nice`.
- User/group identity APIs: `seteuid`, `setuid`, `setreuid`, `setegid`, `setgid`, `setregid`, `chroot`.
- Terminal/path helpers: `ttyname_r`, `ttyname`, `ctermid`, `ptsname`, `ptsname_r`.
- Stdio/text mode: `_cygwin_istext_for_stdio`, `getmode`, `_setmode`, `cygwin_setmode`, `setmode_helper`.
- Utmp/shell/popen APIs: `updwtmp`, `setutent`, `endutent`, `utmpname`, `getutent`, `getutid`, `getutline`, `pututline`, utmpx wrappers, `gethostid`, `getusershell`, `setusershell`, `endusershell`, `popen`, `pclose`.
- `*at` APIs: `gen_full_path_at`, `openat`, `faccessat`, `fchmodat`, `fchownat`, `fstatat`, `utimensat`, `futimesat`, `linkat`, `mkdirat`, `mkfifoat`, `mknodat`, `readlinkat`, `scandirat`, `symlinkat`, `unlinkat`.
- Pipe/tmpfile APIs: `_pipe`, `pipe`, `pipe2`, `tmpfile`.
- Key data abstractions include `path_conv`, `fhandler_base`, `cygheap_fdget`, `cygheap_fdnew`, `cygheap->fdtab`, `pinfo`, `winpids`, `user_groups`, `cygsid`, `tmp_pathbuf`, and NT information records such as `FILE_RENAME_INFORMATION`, `FILE_DISPOSITION_INFORMATION`, and `FILE_STANDARD_INFORMATION`.

## Control Flow

Most public calls start by validating POSIX arguments, resolving paths with `path_conv` or resolving descriptors through `cygheap_fdget`, and then delegating real work to a matching `fhandler` method. `open` builds an `fhandler` from the POSIX path, applies symlink, `O_PATH`, `O_DIRECTORY`, `O_TMPFILE`, FIFO, and procfd rules, opens through `open_with_arch` or fd reopening, then installs the handler into a new descriptor slot. Read/write calls validate access mode and `O_PATH`, call cancellation checkpoints, then invoke `fhandler` read/write methods.

Deletion is one of the most complex flows. `unlink` resolves the path and rejects virtual files, nonexistent paths, and directories. `unlink_nt` then tries modern POSIX delete semantics on suitable local NTFS volumes, falls back to removing read-only attributes, attempts delete disposition, and handles sharing violations by moving files to a recycle-bin-style location via `try_to_bin`. Directory deletion uses `check_dir_not_empty` to distinguish real contents from lingering delete-pending entries. Remote and Samba/NFS cases receive extra post-checks and fallbacks because Windows and network filesystems return inconsistent statuses.

Rename is centralized in `rename2`. It validates empty paths, trailing slashes, dot last components, directory/file replacement rules, virtual filesystem restrictions, mount-point behavior, suffix mangling for `.lnk` and `.exe`, same-file cases, cross-device rejection, and `RENAME_NOREPLACE`. It prefers Windows POSIX rename semantics when supported, otherwise may use transactions, remove read-only destination attributes, unlink existing directories or inaccessible destinations, and retry around transient sharing violations.

Metadata calls use common workers. `stat_worker` builds an `fhandler` from an already resolved path and applies `fhandler_base::stat_fixup`, which normalizes inode, device, and rdev fields for Cygwin devices. `chmod`, `chown`, `fchmod`, `fchown`, and access checks delegate through handlers after filtering mode bits or selecting effective-vs-real credential checks.

Identity-changing calls translate POSIX uid/gid operations into Windows token operations. `seteuid` searches existing process, external, current, and internal tokens, falls back to LSA private-key or S4U authentication, adjusts token owner/group/default DACL, duplicates impersonation tokens, updates Cygwin user state, and recreates user shared state when the SID changes. Group changes update primary group information on process and impersonation tokens.

The `*at` family shares `gen_full_path_at`, which composes absolute POSIX paths from a directory fd, `AT_FDCWD`, or the current working directory. Wrappers then forward to the non-`at` implementation or to lower-level workers, preserving flags like `AT_SYMLINK_NOFOLLOW`, `AT_EMPTY_PATH`, and `AT_EACCESS` where supported.

## Dependencies

- Cygwin internals: `winsup.h`, `path.h`, `fhandler.h`, `dtable.h`, `cygheap.h`, `pinfo.h`, `shared_info.h`, `security.h`, `sigproc.h`, `registry.h`, `environ.h`, `tls_pbuf.h`, `sync.h`, `child_info.h`.
- Newlib/POSIX headers: `sys/stat.h`, `sys/vfs.h`, `sys/statvfs.h`, `sys/uio.h`, `unistd.h`, `sys/wait.h`, `dirent.h`, `utmp.h`, `utmpx.h`, `sys/reent.h`.
- NT native APIs and structures from `ntdll.h`, including file open, query, rename, disposition, directory query, flush, token, transaction, and object directory functions.
- Win32 APIs for handles, process priority, registry-backed machine identity, random values, and device enumeration.
- External helpers declared here include `symlink_worker`, `utimens_worker`, Cygwin spawn machinery, pipe handlers, and security/token helpers.

## Integration Points

This file sits on the public libc ABI boundary: many functions are exported directly or aliased to underscore-prefixed names. It is tightly coupled to the descriptor table and `fhandler` class hierarchy; most object-specific behavior is implemented by handlers while this file enforces syscall-level POSIX rules.

It integrates with process management through `myself`, `pinfo`, `winpids`, `child_info_spawn`, `waitpid`, and process-group/session fields. It integrates with security through `cygheap->user`, Windows access tokens, SIDs, group state, and user profile loading. It also integrates with path conversion and mount/symlink semantics through `path_conv`, suffix handling, procfd reopening, and root/cwd state.

The end of the file provides exported aliases such as `_close`, `_open`, `_read`, and `fdatasync`, making these implementations visible to Cygwin/newlib callers under multiple ABI names.

## Risks

- Filesystem behavior is highly conditional on Windows version, local vs remote filesystem, NTFS/ReFS/NFS/Samba/NetApp quirks, transactions, read-only attributes, sharing modes, and reparse points. Small changes can break POSIX compatibility in narrow environments.
- `try_to_bin` and `unlink_nt` deliberately manipulate names, recycle directories, delete dispositions, and hardlink attributes; failures can leave renamed or delete-pending files, especially under sharing violations.
- `rename2` has many suffix and same-file special cases. `.exe` and `.lnk` suffix inference is compatibility-sensitive and can produce surprising target paths if altered incorrectly.
- Token-switching code in `seteuid`/`setegid` is security-sensitive. Incorrect token selection, ownership, DACL, or impersonation handling could create privilege loss or privilege escalation bugs.
- Many wrappers use `__try`/`__except` for user-pointer faults. Missing fault guards around new pointer dereferences would change error behavior.
- Several APIs maintain static process-local state (`utmp_fd`, shell file pointer/index, `ttyname` buffer), so thread-safety is limited where POSIX permits it.

## Test and Build Signals

Useful signals include successful Cygwin runtime build/link with exported syscall symbols, descriptor-table tests for open/read/write/dup/close/close_range, POSIX conformance tests for unlink and rename edge cases, and filesystem matrix tests across NTFS, ReFS, remote SMB/Samba/NFS, read-only attributes, hardlinks, symlinks, reparse points, directories, and in-use files.

Additional tests should cover `*at` path composition, `O_PATH`, `O_TMPFILE`, text/binary setmode propagation to stdio, utmp read/write behavior, popen/pclose child status handling, uid/gid changes under normal, privileged, restricted-token, and external-token scenarios, and process priority/group/session calls. Since the file touches many exported ABI functions, compile warnings, symbol export checks, and broad runtime regression suites are important build signals.
