# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/nfs.h

Purpose: Provides internal NFS metadata definitions for Cygwin path and stat handling on Windows NFS/SFU filesystems. It models RFC 1813 file attributes as returned through Windows extended attributes.

Important APIs/data structures: `NFS_ACT_ON_LINK`, `NFS_SYML_TARGET`, and `NFS_V3_ATTR` name Windows EA fields. `ftype3` maps NFS file types. Packed `nfs_timestruc_t` and `fattr3` encode NFSv3 type, mode, link count, uid/gid, size, device, fsid, fileid, and timestamps. `nfs_aol_ffei_t` describes a full EA information query for the act-on-link attribute. Externs expose `nfs_aol_ffei`, `nfs_type_mapping`, and `nfs_fetch_fattr3`.

Control flow: Consumers call `nfs_fetch_fattr3(HANDLE, fattr3 *)` to populate NFS attributes, then map NFS type/mode/id/time fields into Cygwin file metadata. No control flow is implemented in the header.

Dependencies: Requires Windows `HANDLE`, `NTSTATUS`, `ULONG`/`UCHAR`/`USHORT`/`CHAR`, and fixed-width integer types. The packed layout is part of the interface with Windows NFS EA data.

Integration points: `path.h` stores `fattr3` in `path_conv_handle` and selects it when `fs.is_nfs()` is true. Stat, symlink, and permission paths depend on these fields to avoid treating NFS like ordinary NTFS.

Risks: Incorrect packing or field interpretation can corrupt file type, inode, uid/gid, and timestamp reporting. NFS servers may omit or vary EA behavior; callers need fallbacks for failed `nfs_fetch_fattr3`.

Test/build signals: Build should validate type availability. Runtime signals include stat on NFS regular files, directories, symlinks, FIFOs/devices, uid/gid mapping, inode stability through `fileid`, timestamp conversion, and link handling via `NFS_ACT_ON_LINK`.
