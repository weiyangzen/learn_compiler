# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/dev_disk.cc

## Purpose

This file implements the virtual `/dev/disk` hierarchy and symlinks under `/dev/disk/by-drive`, `/dev/disk/by-id`, `/dev/disk/by-label`, `/dev/disk/by-partuuid`, `/dev/disk/by-uuid`, and `/dev/disk/by-voluuid`. It enumerates Windows disk and partition metadata, presents Linux-like stable names, and resolves each virtual link to the corresponding `/dev/sd*` device path.

## Important APIs and Data Structures

- `fhandler_dev_disk` derives from `fhandler_virtual` and tracks `loc`, `loc_is_link`, `drive_from_id`, and `part_from_id`.
- `dev_disk_location` distinguishes `/dev/disk`, each `by-*` directory, invalid paths, and symlink paths.
- `by_id_entry` stores a generated name and its `(drive, part)` target. Tables of these entries back directory reads and symlink lookup.
- `sanitize_string()`, `sanitize_id_string()`, and `sanitize_label_string()` normalize storage identifiers and volume labels into filesystem-safe names.
- Name-generation helpers include `storprop_to_id_name()`, `partition_to_drive()`, `partition_to_voluuid()`, `partition_to_label_or_uuid()`, and `format_partuuid()`.
- Windows APIs and structures include storage property IOCTLs, drive layout IOCTLs, `STORAGE_DEVICE_DESCRIPTOR`, `STORAGE_DEVICE_UNIQUE_IDENTIFIER`, `DRIVE_LAYOUT_INFORMATION_EX`, `PARTITION_INFORMATION_EX`, `NTFS_VOLUME_DATA_BUFFER`, volume mount APIs, NT directory traversal, and volume-information queries.

## Control Flow

- `init_dev_disk()` lazily parses `get_name()`. It recognizes the `/dev/disk` root, known `by-*` directories, single-link paths below those directories, and invalid deeper paths. For symlink paths it builds the relevant table and uses `bsearch()` to find the named entry, caching drive and partition numbers for later link-target generation.
- `get_by_id_table()` opens the NT `\Device` directory, enumerates `HarddiskN` objects, opens each `Partition0` disk object, optionally creates a whole-disk by-id entry, obtains drive layout data, then loops over partitions to generate names according to the requested location. It sorts entries by name/drive/part and appends `#N` suffixes to duplicate names.
- For `by-id`, `storprop_to_id_name()` queries storage descriptors, sanitizes vendor/product/serial fields, prefixes bus type, and adds a hash from the device unique identifier when the identifying data is too short.
- For `by-drive`, `partition_to_drive()` maps a harddisk partition to a volume GUID path and then to the first drive-letter mount point.
- For `by-voluuid`, `partition_to_voluuid()` extracts a volume GUID from the Windows volume name. For `by-label` and `by-uuid`, `partition_to_label_or_uuid()` opens the partition and queries label or serial data, preferring a 64-bit NTFS serial number for UUIDs when available. For `by-partuuid`, `format_partuuid()` formats GPT partition GUIDs and Linux-compatible MBR serial/offset names.
- `exists()` reports directory, symlink, or none based on the parsed location.
- `fstat()` reports symlink mode for generated links and directory mode for generated directories, with `get_ino()` as inode source.
- `opendir()` builds and stores a table for `by-*` directories, or no table for the root. It then delegates to `fhandler_virtual::opendir()` and configures dot-entry flags.
- `readdir()` emits `.` and `..`, then either the fixed `by-*` directory names for `/dev/disk`, or the table-backed symlink names for a specific `by-*` directory.
- `open()` allows directory-style read opens, rejects exclusive creation with `EEXIST`, rejects write-only with `EISDIR`, returns `EROFS` for create on invalid virtual locations, and marks successful opens as no-handle directory opens.
- `fill_filebuf()` materializes symlink targets as relative paths such as `../../sda` or `../../sda1`, including two-letter disk suffixes after `sdz`.

## Dependencies

- Cygwin virtual fhandler behavior from `fhandler_virtual`, including `opendir()`, `closedir()`, `open()`, `filebuf`, `get_ino()`, and virtual symlink mechanics.
- Cygwin path and temporary-buffer helpers: `path_prefix_p`, `tmp_pathbuf`, `cstrdup`, `cfree`, and small-formatting functions.
- Windows NT object namespace access and storage/volume IOCTL definitions from `storduid.h`, `winioctl.h`, and related NT headers.
- The `/dev/sd*` block-device naming convention shared with disk and partition fhandlers elsewhere in the Cygwin device layer.

## Integration Points

- Extends the `/dev` namespace with Linux-like persistent disk aliases and directory listings.
- Resolves generated aliases back to `/dev/sd*` paths through virtual symlink file buffers, so normal path resolution can reach the actual block devices.
- Uses the same drive/partition bounds as `/dev` dynamic disk enumeration, keeping `/dev/disk` aligned with visible block-device names.
- Provides users and scripts with stable identifiers by bus/product/serial, volume label, filesystem serial, volume GUID, partition GUID, and drive letter.

## Risks

- Enumeration is expensive and stateful: every lookup or directory open may traverse `\Device`, open disks, issue IOCTLs, and query volume metadata.
- Storage metadata quality varies by driver and bus. Missing or short vendor/product/serial data requires hashing; IOCTL failures can omit entries.
- Duplicate names are resolved by appending `#N`; callers expecting exact Linux naming may need to handle this Cygwin-specific duplicate marker.
- Only the first drive-letter mount point is used for `by-drive`; multiple drive letters or mount paths are not fully represented.
- Filesystem label and serial queries fail on unsupported filesystems, inaccessible volumes, or unrecognized partitions.
- Manual table allocation and `DIR->__d_internal` ownership must be paired correctly across error paths, `closedir()`, and shrinking reallocations.

## Test and Build Signals

- Build coverage should confirm availability of storage descriptor, unique-id, drive-layout, NTFS volume, and volume-information declarations.
- Runtime tests should cover `stat` and `readlink` for each `by-*` location, `opendir/readdir/closedir`, duplicate-name handling, invalid paths, create/write rejection, and symlink targets for disks beyond `sdz`.
- Hardware matrix tests are important: SATA/NVMe/USB/virtual disks, GPT and MBR partition tables, missing serials, duplicate labels, NTFS and non-NTFS filesystems, unmounted partitions, multiple drive-letter mount points, and permission-restricted disks.
