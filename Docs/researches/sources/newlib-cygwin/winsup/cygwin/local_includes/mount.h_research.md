# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/mount.h

## Purpose

`mount.h` declares Cygwin's internal mount table, filesystem classification, cygdrive handling, and DOS drive mapping interfaces. It is central to translating between POSIX paths and Windows/native paths and to recording filesystem capabilities that affect file operations.

The header also documents compatibility-sensitive layout constraints for `mount_info`.

## Important APIs/Data Structures

Key enums:

- `disk_type` classifies devices as no disk, CD-ROM, floppy, hard disk, SMB share, or NFS share.
- `fs_info_type` classifies filesystems such as `fat`, `exfat`, `ntfs`, `refs`, `samba`, `nfs`, `netapp`, `cdrom`, `udf`, `cifs`, `afs`, and `prlfs`.

`fs_names[]` maps filesystem type names to block-device status. Comments warn that new types and ordering must match `fs_names` in the implementation.

`class fs_info` stores volume flags, Samba version, maximum component-name length, filesystem type, capability bits, serial number, and the Windows filesystem name. It exposes generated status accessors, filesystem-type helpers, `what_fs()`, `got_fs()`, `serial_number()`, `fsname()`, and `update()`.

`class mount_item` stores one mount entry: native path, POSIX path, path lengths, and mount flags. It can initialize itself, expose `mntent`, and build a Win32 path.

`class mount_info` owns up to `MAX_MOUNTS` entries, cygdrive defaults, sorted indexes, and conversion methods between POSIX and Win32 paths.

`class dos_drive_mappings` tracks NT device paths and DOS mount aliases, with iteration and path fixup helpers.

## Control Flow

Mount setup flows through `mount_info::init()`, which populates the table from root/default entries and fstab sources. Mounts are added or removed through `add_item()` and `del_item()`, then sorted for path lookup.

Path conversion flows are split by direction:

1. `conv_to_win32_path()` maps a POSIX path through the mount table or cygdrive rules and returns a Windows path plus device/flag information.
2. `conv_to_posix_path()` maps Windows or wide Windows paths back to POSIX form.
3. `cygdrive_win32_path()`, `cygdrive_posix_path()`, and `cygdrive_getmntent()` handle automatically generated drive mounts.

Filesystem information is populated by `fs_info::update()`, after which callers query capability flags such as ACL support, case sensitivity behavior, inode quality, SSD status, and known filesystem bugs.

`dos_drive_mappings` constructs a mapping list, can rewrite a matching path with `fixup_if_match()`, and iterates DOS mounts with `next_dos_mount()`.

## Dependencies

The header depends on Cygwin and Windows types and macros not declared here: `LPCWSTR`, `PUNICODE_STRING`, `HANDLE`, `WCHAR`, `PWCHAR`, `CYG_MAX_PATH`, `IMPLEMENT_STATUS_FLAG`, `struct mntent`, `reg_key`, and `struct device`.

It also depends on C string functions such as `memset` being available to inline `fs_info::clear()`.

The filesystem enum has a strict dependency on the implementation-side `fs_names` ordering.

## Integration Points

This header integrates with path conversion, mount and unmount operations, `/etc/fstab` parsing, `getmntent`, cygdrive pseudo-mounts, filesystem capability detection, and DOS drive/NT device path translation.

Filesystem capability bits influence downstream file behavior: ACL handling, inode generation, case sensitivity, reopen behavior, directory info queries, and DOS filename limitations.

`mount_info` appears to live in a compatibility-sensitive shared area. The comment says its layout is checksummed to determine compatibility between Cygwin versions.

## Risks

The `mount_info` layout is ABI-sensitive. Reordering fields or making gratuitous organization changes can break compatibility checks between Cygwin versions.

`MAX_MOUNTS` is a fixed static limit. The header comment acknowledges the static allocation is imperfect; overflow and user-facing mount failures must be handled cleanly.

The filesystem enum ordering is contract-sensitive. Adding or reordering `fs_info_type` entries without matching `fs_names` would misclassify filesystems.

Path conversion is security-sensitive. Incorrect longest-prefix matching, cygdrive handling, slash behavior, or wide/narrow conversion can redirect file operations to the wrong path.

Filesystem bug flags must be accurate. Mislabeling a filesystem as having good inode support, ACLs, or safe reopen behavior can cause data corruption, permission errors, or broken POSIX semantics.

## Test/Build Signals

Build validation should catch enum/name table mismatches only if implementation-side checks exist; otherwise review must enforce the comment contract.

Runtime tests should cover mount add/delete, root mount setup, `/usr/bin` and `/usr/lib` recognition, POSIX-to-Win32 and Win32-to-POSIX conversion, cygdrive paths, drive-letter and UNC inputs, fstab parsing, `getmntent`, filesystem detection for NTFS/FAT/network shares, and path cases around trailing slashes and `__CCP_APP_SLASH`.

Compatibility tests should verify that shared `mount_info` layout changes are intentional and reflected in the version compatibility mechanism.
