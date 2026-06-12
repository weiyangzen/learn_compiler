# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/dev.cc

## Purpose

This file implements `/dev` directory behavior. It combines a real on-disk `/dev` directory, when present, with Cygwin's internal device table and dynamic disk/partition entries, while making `/dev` behave as a non-removable read-only virtual directory when no backing directory exists.

## Important APIs and Data Structures

- `fhandler_dev` derives from `fhandler_disk_file` and adds state for internal device enumeration: `devidx`, `dir_exists`, `drive`, and `part`.
- `dev_storage_scan_start`, `dev_storage_size`, and `dev_storage_end` bound the internal Cygwin device table.
- `device_cmp()` compares an on-disk entry name with a device-table name stripped of the `/dev` prefix; it is used with `bsearch()` to suppress duplicate virtual entries when users have real files under `/dev`.
- `hd_pattern` names NT disk partitions as `\\Device\\Harddisk%u\\Partition%u` for dynamic block-device discovery.
- Windows NT APIs include `NtQueryAttributesFile`, `InitializeObjectAttributes`, and Unicode-string helpers.

## Control Flow

- `open()` rejects exclusive create with `EEXIST` and write-only open with `EISDIR`. It filters `O_CREAT` before trying `fhandler_disk_file::open()` to avoid accidentally creating `/dev`. If no real directory opens, it opens a null handle and records `dir_exists = false`.
- `close()` delegates to `fhandler_disk_file::close()`.
- `fstat()` returns real disk metadata when `pc.fs_got_fs()` indicates a real filesystem path; otherwise it fabricates a virtual directory stat.
- `fstatvfs()` opens the handler if necessary, delegates to the disk file implementation for real `/dev`, or returns a read-only virtual filesystem record for synthetic `/dev`.
- `rmdir()` always fails with `ENOTEMPTY`, preserving `/dev` as a special directory.
- `opendir()` first tries real disk directory opening. If that fails, it allocates and initializes a minimal `DIR` manually, opens the handler if no fd was supplied, marks close-on-exec, and initializes synthetic enumeration state. `devidx` starts as `NULL` for real directories and at the internal device table for synthetic directories.
- `readdir()` first reads real directory entries if `devidx` is `NULL`, filtering out names that correspond to internal devices so virtual entries do not duplicate user-created files. After real entries are exhausted, it walks `dev_storage`, skips deprecated or nonexistent devices, fills `dirent` metadata, gives console aliases the controlling tty inode, and finally scans NT hard-disk partition paths to synthesize block-device entries.
- `rewinddir()` resets the internal device cursor and disk/partition position; for real directories it also delegates to `fhandler_disk_file::rewinddir()`.

## Dependencies

- Cygwin device registry declarations from `devices.h`, including `_device`, `device`, major/minor helpers, `exists()`, `type()`, and generated device names.
- Cygwin process and terminal state through `myself->ctty` for console-related inode mapping.
- Disk-file handler behavior for real directory operations.
- NT object namespace access for dynamic hard-disk partition discovery.

## Integration Points

- Supplies the top-level `/dev` namespace used by many other fhandlers and path conversion logic.
- Merges real `/dev` content with built-in Cygwin devices, allowing user-created files to override or suppress virtual entries by name.
- Generates dynamic block device entries matching discovered `\\Device\\HarddiskN\\PartitionM` objects.
- Works with `fhandler_dev_disk` and related device handlers by exposing `/dev/disk`, disk devices, tty devices, and other table-defined endpoints in the same namespace.

## Risks

- The merge between real directory entries and virtual devices depends on the internal device table being sorted compatibly with `device_cmp()` and `bsearch()`.
- Dynamic partition scanning is bounded at 128 drives and 64 partitions per drive; devices outside those bounds are not listed.
- Manual `DIR` allocation for virtual `/dev` must stay consistent with the broader Cygwin `DIR` layout.
- NT object namespace queries can fail for permissions, device state, or Windows-version differences; failures mostly skip entries rather than surfacing detailed errors.

## Test and Build Signals

- Build coverage should catch mismatches in `device`, `_device`, `DIR`, and fhandler declarations.
- Runtime tests should cover `/dev` with and without a real backing directory, duplicate suppression, `.` handling, stat/statvfs behavior, write/create rejection, `rmdir` failure, rewind behavior, console alias inode behavior, and block-device enumeration.
- Disk enumeration tests should include systems with no extra partitions, multiple disks, missing partitions, and permission-restricted devices.
