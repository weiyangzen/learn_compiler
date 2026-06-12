# Research: sources/newlib-cygwin/winsup/cygwin/quotactl.cc

## Purpose

`quotactl.cc` implements a Linux-modeled `quotactl` interface on top of Windows filesystem quota APIs. It supports user and group quota commands for block devices backed by NTFS quota information.

## Important APIs/Data Structures

The public API is `quotactl(int cmd, const char *special, int id, caddr_t addr)`.

Important structures include Linux quota types `dqblk` and `dqinfo`, Windows `FILE_FS_CONTROL_INFORMATION`, `FILE_GET_QUOTA_INFORMATION`, and `FILE_QUOTA_INFORMATION`, and SIDs resolved with `sidfromuid` or `sidfromgid`. `PGQI_SIZE` and `PFQI_SIZE` size stack buffers containing quota structures plus a maximum SID.

## Control Flow

`quotactl` splits `cmd` into quota type and subcommand, validates that the type is user or group quota, and selects required file access. For quota-specific commands it resolves `id` to a SID, except `id == -1`, which is treated as a Windows extension for default quota limits.

The function validates `special` with `path_conv`, requires an existing block device, builds an NT object path to the NTFS quota index `\ $Extend \ $Quota:$Q:$INDEX_ALLOCATION`, and opens it with `NtOpenFile`.

Command handling then maps Linux operations to Windows calls: quota on/off updates volume quota flags, get format returns `QFMT_VFS_V1`, get info fills grace fields with unlimited values, get quota reads either volume defaults or SID-specific quota data, and set quota writes either volume defaults or SID-specific quota data. NT failures are converted to `errno`.

## Dependencies

This file depends on Cygwin security SID conversion, path conversion, NT file and volume information APIs, quota constants from `<sys/quota.h>`, mount/block device metadata, and Cygwin exception handling for user buffers.

## Integration Points

The implementation is the POSIX/Linux compatibility layer over Windows quota storage. It integrates Cygwin uid/gid mappings with Windows SIDs and exposes NTFS quota limit/usage fields through Linux quota structures. It is currently NTFS-specific according to the in-source FIXME.

## Risks

The NT quota index path is filesystem-specific and may not work on non-NTFS filesystems. Inode quota fields and grace periods are largely synthetic or unsupported. `Q_SYNC` and `Q_SETINFO` report success without meaningful Windows-side work. Unit conversions between quota blocks and bytes must preserve `UINT64_MAX`/`-1` sentinel values.

Access rights and SID resolution can cause behavior differences between users and administrators. Bad user buffers are guarded, but only within command-specific blocks.

## Test/Build Signals

Tests should cover invalid command types, user and group quota id resolution, default quota `id == -1`, non-block-device paths, missing devices, quota on/off flag changes, get/set block limits, and NT error-to-errno conversion. Build coverage requires Windows quota information declarations and Cygwin SID helpers.
