# Research: sources/newlib-cygwin/winsup/cygwin/nfs.cc

## Purpose

`nfs.cc` provides small NFS-specific metadata helpers for Cygwin's Windows NFS integration. It defines global extended-attribute descriptors and a function to fetch NFSv3 file attributes from a Windows file handle.

## Important APIs and Data Structures

- `nfs_aol_ffei` is a `FILE_FULL_EA_INFORMATION`-style descriptor initialized for the `NFS_ACT_ON_LINK` extended attribute.
- `nfs_type_mapping` maps NFS file type values to POSIX `S_IF*` mode bits.
- `nfs_fetch_fattr3(HANDLE h, fattr3 *fattr_buf)` queries the `NFS_V3_ATTR` extended attribute and optionally copies the returned `fattr3`.

## Control Flow

`nfs_fetch_fattr3` builds a `FILE_GET_EA_INFORMATION` request for the `NFS_V3_ATTR` name, queries extended attributes with `NtQueryEaFile`, and on success locates the returned attribute payload immediately after the EA name in the `FILE_FULL_EA_INFORMATION` buffer. If the caller supplied `fattr_buf`, it copies the `fattr3` payload there and returns the NT status.

## Dependencies

The file depends on `winsup.h`, `sys/fcntl.h`, `nfs.h`, `ntdll.h`, `NtQueryEaFile`, `IO_STATUS_BLOCK`, NFS EA name constants, and the NFS `fattr3` structure definition.

## Integration Points

- Filesystem code that detects Microsoft NFS can use `nfs_fetch_fattr3` to obtain Unix-like metadata not available through ordinary Windows file information classes.
- `nfs_type_mapping` supports translation from NFS type values into POSIX mode bits for stat-like results.
- `nfs_aol_ffei` is a reusable EA descriptor for act-on-link semantics when operating on NFS links.

## Risks

- The payload offset assumes the EA response layout and name length are exactly as requested.
- Attribute availability depends on the Windows NFS client and server support for these EAs.
- The function returns raw NT status, so callers must consistently translate or handle failures.
- No size/version validation is performed beyond successful `NtQueryEaFile`.

## Test and Build Signals

- Build signals include consistency of `NFS_ACT_ON_LINK`, `NFS_V3_ATTR`, `fattr3`, and EA buffer structure sizes.
- Runtime tests require an NFS-backed handle that exposes the expected EAs; useful cases include regular files, directories, symlinks, missing EA support, and null `fattr_buf`.
