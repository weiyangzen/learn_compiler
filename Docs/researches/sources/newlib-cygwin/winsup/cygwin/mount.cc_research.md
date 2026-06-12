# Research: sources/newlib-cygwin/winsup/cygwin/mount.cc

## Purpose

`mount.cc` implements Cygwin mount-table management, POSIX-to-Win32 and Win32-to-POSIX path conversion, filesystem capability detection, fstab parsing, cygdrive handling, `mount`/`umount` syscalls, `getmntent` iteration, and DOS drive mapping enumeration. It is central to how Cygwin gives Windows paths POSIX namespace semantics.

## Important APIs and Data Structures

- `mount_info` methods: `init`, `conv_to_win32_path`, `conv_to_posix_path`, `cygdrive_posix_path`, `cygdrive_win32_path`, `from_fstab_line`, `from_fstab`, `write_cygdrive_info`, `get_cygdrive_info`, `sort`, `add_item`, `del_item`, `getmntent`, `get_mounts_here`, and `free_mounts_here`.
- `mount_item` methods: `build_win32`, `init`, and `getmntent`.
- Exported APIs: `mount`, `umount`, `cygwin_umount`, `setmntent`, `getmntent`, `getmntent_r`, `endmntent`, `fstab_read_flags`, and `fstab_list_flags`.
- Filesystem detection: `fs_info::update`, `fs_info_cache`, `smb_extended_info`, `fs_names`, `get_device_type`, and `get_disk_type`.
- Drive enumeration: `dos_drive_mappings`, `resolve_dos_device`, `fixup_if_match`, `next_dos_mount`, and destructor cleanup.

## Control Flow

Initialization creates an immutable automatic root mount from the Cygwin installation root, sets the default cygdrive prefix, reads system fstab, and adds automatic `/usr/bin` and `/usr/lib` mounts when absent. User initialization reads the user fstab variant under `fstab.d`.

`conv_to_win32_path` starts with device-name detection, UNC/network handling, `/dev/disk`, `/proc`, and cygdrive handling. If none match, it scans `posix_sorted` mounts longest-prefix-first, applies chroot-aware path substitution through `mount_item::build_win32`, and otherwise builds a fallback native path from the current drive. It enforces chroot boundaries before returning.

`conv_to_posix_path` normalizes Win32 input, optionally keeps relative paths, scans native mounts in longest-prefix order, applies chroot unwrapping, falls back to cygdrive paths for drive-letter paths, and slashifies unmounted UNC or native-looking paths.

`from_fstab_line` tokenizes fstab lines, decodes `\040` spaces, parses filesystem type and mount options, handles bind mounts by converting the bound POSIX path to native form, updates cygdrive settings for `cygdrive` entries, expands `usertemp`, and adds ordinary mount items. `add_item` validates and normalizes both sides, prevents unauthorized user overrides of system mounts, tracks root and `/usr` defaults, initializes the entry, and re-sorts both prefix indexes.

Filesystem detection opens or walks up to an accessible volume, queries volume/device/attribute/object-id information, classifies remote and local filesystems, caches results by volume identity, and sets capability and bug flags for NTFS, FAT, exFAT, ReFS, Samba/CIFS, NetApp, NFS, AFS, ClearCase, NetWare, Parallels shared folders, UDF, and related filesystems.

## Dependencies

This file depends on path normalization helpers, Cygwin security/runtime state, `shared_info`, `fhandler` devices, descriptor tables, `cygheap`, TLS buffers, and NT native APIs. It uses Win32/NT APIs such as `NtOpenFile`, `NtQueryVolumeInformationFile`, `QueryDosDeviceW`, `GetLogicalDriveStringsW`, `FindFirstVolumeW`, `FindNextVolumeW`, `GetVolumePathNamesForVolumeNameW`, symbolic-link object queries, and registry-like runtime helpers.

## Integration Points

- `shared.cc` calls `mountinfo.init` during per-user shared initialization.
- Path conversion is consumed throughout file handling, process startup, `/proc`, `/dev`, chroot, symlink, and descriptor code.
- `fs_info::update` feeds filesystem behavior decisions used by file handlers and `getmntent` output.
- `getmntent` uses TLS buffers so callers see stable strings during iteration.
- Cygdrive configuration in `mount_info` affects `/cygdrive`, `/proc/cygdrive`, UNC defaults, and generated mount entries for drive letters.

## Risks

- Path translation must balance Cygwin POSIX semantics, Windows native prefixes, UNC syntax, chroot boundaries, and case sensitivity; small prefix-order errors can redirect paths incorrectly.
- Filesystem detection encodes many server-specific heuristics; Windows or third-party filesystem behavior changes can invalidate assumptions.
- Mount-table mutation is constrained by `MAX_MOUNTS`, immutable entries, user/system precedence, and sorted indexes; inconsistencies can affect every path lookup.
- `from_fstab_line` treats malformed lines leniently, so invalid mounts can be silently skipped except for reported option errors.
- `getmntent_r` copies multiple strings into one caller buffer and returns empty strings if `buflen` is insufficient for later fields.

## Test and Build Signals

- Build signals include consistency with `mount.h` enum ordering, `fs_names`, mount flag constants, and device definitions.
- Runtime tests should cover root/default mount initialization, system vs user fstab precedence, bind mounts, cygdrive prefix changes, chroot path rejection, UNC translation, `/proc` and `/dev` special paths, mount add/delete errors, `getmntent` enumeration, and representative filesystem classifications.
- Regression tests should include paths with spaces, trailing slashes, drive-relative inputs, native `\\?\`/`\??\` forms, volume mount points, and remote shares.
