# Research: sources/newlib-cygwin/winsup/cygwin/ntea.cc

## Purpose

`ntea.cc` implements Cygwin's Linux-compatible extended attribute API on top of Windows NT extended attributes. It exposes `getxattr`, `listxattr`, `setxattr`, `removexattr`, and their `l*`/`f*` variants while restricting application-visible names to the Linux `user.` namespace. It also provides lower-level `read_ea` and `write_ea` helpers used through file handlers.

## Important APIs and Data Structures

- `read_ea(HANDLE, path_conv&, const char *, char *, size_t)` reads either one EA value or a list of EA names using `NtQueryEaFile`.
- `write_ea(HANDLE, path_conv&, const char *, const char *, size_t, int)` creates, replaces, or removes one EA using `NtSetEaFile`.
- `getxattr_worker` and `setxattr_worker` adapt path-based calls to `path_conv`, `build_fh_pc`, and `fhandler_base::fgetxattr`/`fsetxattr`.
- Public exported APIs: `getxattr`, `lgetxattr`, `fgetxattr`, `listxattr`, `llistxattr`, `flistxattr`, `setxattr`, `lsetxattr`, `fsetxattr`, `removexattr`, `lremovexattr`, and `fremovexattr`.
- Windows EA structures: `FILE_GET_EA_INFORMATION` for selecting an EA by name and `FILE_FULL_EA_INFORMATION` for reading or writing name/value records.
- Constants: `_XATTR_NAME_MAX_ONDISK_` accounts for stripping the `user.` prefix on disk, and `EA_BUFSIZ` is capped at `XATTR_SIZE_MAX` because large EA query buffers fail on some remote shares.

## Control Flow

Path-based public calls first validate required inputs, create a `path_conv` with either `PC_SYM_FOLLOW` or `PC_SYM_NOFOLLOW`, and call a worker. The worker fails early on `path_conv` errors, returns `ENOENT` if the path does not exist, otherwise builds a file handler from the resolved path and delegates to the handler's xattr methods.

FD-based public calls obtain a `cygheap_fdget`, reject bad descriptors and `O_PATH` descriptors with `EBADF`, then delegate directly to the descriptor's file handler.

`read_ea` can operate on an incoming handle or open the file itself with `READ_CONTROL | FILE_READ_EA`. If a specific name is requested, it requires the `user.` prefix, strips it for NT storage, builds a `FILE_GET_EA_INFORMATION` filter, and queries with `NtQueryEaFile`. It maps missing EAs, unsupported devices, NFS special behavior, and access failures to POSIX errno values. If listing all names, it loops through EA records, prepends `user.` to each name, lowercases names on NTFS, and stops when NT's remote-share duplicate-last-entry bug is detected by comparing the previous name.

`write_ea` opens as needed with `FILE_WRITE_EA`, requires `user.` names, maps removals to replace semantics, enforces `XATTR_CREATE`/`XATTR_REPLACE`, checks current existence through `read_ea`, builds a `FILE_FULL_EA_INFORMATION` record, and calls `NtSetEaFile`. It handles access-denied reopen fallback through `path_conv::init_reopen_attr` similarly to reads.

## Dependencies

- NT native APIs and structures from `ntdll.h`: `NtOpenFile`, `NtQueryEaFile`, `NtSetEaFile`, `NtClose`, `OBJECT_ATTRIBUTES`, and `IO_STATUS_BLOCK`.
- Cygwin path and file-handler infrastructure: `path_conv`, `stat_suffixes`, `build_fh_pc`, `fhandler_base`, `cygheap_fdget`, and descriptor flags.
- Cygwin filesystem classification through `path_conv`/`fs_info`, especially `fs_is_nfs()` and `fs_is_ntfs()`.
- POSIX xattr constants and limits from `<attr/xattr.h>` and `<cygwin/limits.h>`.
- Cygwin exception and errno helpers: `__try`, `__except`, `__leave`, `set_errno`, `__seterrno_from_nt_status`, `debug_printf`.

## Integration Points

- File handlers call `read_ea` and `write_ea` to implement handler-specific xattr operations for resolved filesystem objects.
- Public libc-facing xattr functions integrate with `path.cc` path conversion and symlink-follow policy.
- NFS behavior overlaps with `path.cc` symlink support, which also uses EAs for NFS symlink targets; this file carefully maps generic xattr behavior to `ENOTSUP` on NFS where appropriate.
- Linux userland tools see names with a `user.` prefix even though NT stores the stripped name.

## Risks

- Only `user.` attributes are supported. Tools expecting `system.`, `security.`, or `trusted.` namespaces receive `ENOTSUP`.
- `setxattr` and `lsetxattr` reject zero-sized values with `EINVAL`; this is a visible semantic choice and can differ from platforms that permit empty xattrs.
- Remote shares have documented `NtQueryEaFile` quirks, including last-entry repetition and 64 KiB buffer sensitivity; regressions may hang listing or misreport attributes.
- Case handling differs by filesystem. NTFS EA names are lowercased for Linux namespace compatibility, but other filesystems may preserve returned case.
- Existence checks for `XATTR_CREATE` and `XATTR_REPLACE` are non-atomic relative to later `NtSetEaFile`; concurrent EA updates can race.
- Error mapping is filesystem-specific, especially `STATUS_NOT_FOUND` on NFS and `STATUS_EA_TOO_LARGE`; incorrect mapping breaks POSIX compatibility expectations.

## Test/Build Signals

- Build should resolve NT EA structures, xattr constants, `stat_suffixes`, and file-handler methods.
- Functional tests should cover get/list/set/remove on regular files, symlink-follow versus no-follow paths, and fd variants.
- Error tests should cover missing path, missing attribute, invalid namespace, overly long names, too-small output buffers, zero-size set calls, bad descriptors, and `O_PATH` descriptors.
- Filesystem-specific tests should include NTFS name lowercasing, unsupported filesystem behavior, NFS behavior, and remote-share listing termination.
- Race-sensitive behavior around `XATTR_CREATE`/`XATTR_REPLACE` should be treated as best-effort unless a higher-level lock is introduced.
