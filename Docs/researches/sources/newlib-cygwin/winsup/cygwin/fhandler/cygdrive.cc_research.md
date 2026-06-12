# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/cygdrive.cc

## Purpose

This file implements the virtual `/cygdrive` directory handler. It presents available Windows drive letters as directory entries under Cygwin's POSIX namespace and reports the mount point as a read-only virtual directory.

## Important APIs and Data Structures

- `fhandler_cygdrive` derives from `fhandler_disk_file`, reusing disk-directory behavior where possible while overriding open, stat, statvfs, and directory iteration.
- `__DIR_drives` is stored in `DIR->__d_internal` and contains `pbuf`, the `GetLogicalDriveStrings` buffer, plus `pdrive`, the current string-list cursor.
- `MAX_DRIVE_BUF_LEN` sizes the drive-string buffer for all possible drive letters plus terminators.
- Windows and network APIs include `GetLogicalDriveStrings`, `GetFileAttributes`, `NetUseGetInfo`, and `NetApiBufferFree`.
- Cygwin helpers include `get_disk_type`, `readdir_get_ino`, `open_null`, and `user_shared->warned_msdos`.

## Control Flow

- `open()` rejects exclusive creation with `EEXIST`, rejects write-only opens with `EISDIR`, and otherwise opens a fake `\\Device\\Null` handle because `/cygdrive` itself is virtual.
- `fstat()` starts from `fhandler_base::fstat()`, then reports inode `2`, directory mode, execute/read permissions, and a single link.
- `fstatvfs()` returns an empty read-only virtual filesystem description with 4096-byte block sizes and `NAME_MAX`.
- `opendir()` delegates initial setup to `fhandler_disk_file::opendir()`, allocates `__DIR_drives`, fills the Windows drive string list, and points `pdrive` at the first entry.
- `readdir()` advances through the drive string list. It filters unavailable SMB shares by querying `NetUseGetInfo`, skips floppy drives, validates other drives with `GetFileAttributes`, emits a lowercase one-letter entry, computes an inode, and advances the cursor. At the end it returns `ENMFILE` after dot handling.
- `rewinddir()` resets the cursor to the beginning of the stored drive list and resets directory position.
- `closedir()` frees the internal drive iterator.

## Dependencies

- Cygwin fhandler directory code from `fhandler_disk_file`, including `opendir()` and directory state conventions.
- Device and filesystem helpers from `path.h`, `security.h`, `cygerrno.h`, `dtable.h`, `cygheap.h`, and `shared_info.h`.
- Windows logical-drive and network-use APIs. SMB filtering depends on LAN Manager headers and status values such as `USE_OK`.

## Integration Points

- Supplies directory entries for the `/cygdrive` mount prefix used to expose Windows drive letters as POSIX path roots.
- Sets `user_shared->warned_msdos` when returning drive-letter entries, linking enumeration to Cygwin's broader MS-DOS path warning state.
- Uses Cygwin inode generation for returned drive roots so directory consumers receive stable-ish `dirent` metadata.
- Shares `DIR` layout and `dirent_saw_dot` conventions with the rest of Cygwin directory handling.

## Risks

- The drive list is captured at `opendir()` time, so drives mounted or removed during iteration are not reflected until reopening or rewinding after a new `opendir()`.
- SMB filtering trades immediate accuracy for avoiding network timeouts; unavailable shares can remain hidden until Windows updates status.
- `GetFileAttributes` checks can still race with drive removal or permission changes.
- The internal `DIR->__d_internal` allocation is owned manually and must be freed on close to avoid leaks.

## Test and Build Signals

- Build coverage should confirm the file has access to `LM` network declarations, Cygwin disk-type helpers, `DIR` internal fields, and `fhandler_cygdrive` declarations.
- Runtime tests should cover `stat /cygdrive`, `statvfs`, read-only open behavior, rejected write/exclusive-create opens, drive enumeration with local fixed drives, absent floppy drives, unavailable SMB mappings, rewind behavior, and close cleanup.
- Integration tests should compare returned entry names and inode values with Cygwin path resolution for `/cygdrive/<letter>`.
