# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/floppy.cc

## Purpose
`floppy.cc` implements raw floppy, disk, partition, and similar block-device access for Cygwin. It wraps low-level Windows device I/O with POSIX-style read, write, seek, close, dup, and Linux block-device ioctls, while adding buffering for sector alignment and workarounds for Windows raw disk write restrictions.

## Important APIs/Data Structures
- `fhandler_dev_floppy` derives from `fhandler_dev_raw` and implements `open`, `close`, `dup`, `raw_read`, `raw_write`, `lseek`, and `ioctl`.
- `get_drive_info` populates `drive_size`, `bytes_per_sector`, and optional `hd_geometry` from disk geometry and partition information ioctls.
- `read_file` and `write_file` wrap `ReadFile` and `WriteFile` with consistent error capture and tracing.
- `lock_partition` locks the current volume or affected partitions before retrying raw writes that fail with `ERROR_ACCESS_DENIED`.
- `partitions` is a shared reference-counted structure holding partition handles locked on behalf of whole-disk writes.
- `devbuf`, `devbufsiz`, `devbufstart`, `devbufend`, and `devbufalign` implement sector-aligned buffering for non-`O_DIRECT` access.

## Control Flow
`open` delegates to `fhandler_dev_raw::open`, queries geometry and partition size, allocates a sector-aligned buffer unless `O_DIRECT` is requested, and enables extended DASD I/O for non-floppy devices with `FSCTL_ALLOW_EXTENDED_DASD_IO`. Geometry lookup prefers `IOCTL_DISK_GET_DRIVE_GEOMETRY_EX` and partition-info EX calls, then falls back to older geometry and partition ioctls. Floppy devices compute size directly from cylinders, tracks, sectors, and bytes per sector.

`raw_read` first handles previously detected end-of-media conditions. In buffered mode it satisfies reads from `devbuf` when possible, otherwise reads sector-aligned chunks either directly into the caller buffer or into `devbuf`. It clips reads at `drive_size`, translates end-of-media style errors to partial reads or `ENOSPC`, and tracks whether one final buffered block remains after an end-of-media response. In direct mode it reads the requested range after clipping to device size.

`raw_write` handles buffered read-modify-write for unaligned writes. If a prior read buffer is active, it overlays new bytes into that buffer, seeks back, and writes the whole sector-aligned range. For writes smaller than a sector it reads the sector first, seeks back, overlays caller bytes, and writes a full sector. Larger writes are rounded down to sector multiples that fit in the aligned buffer. `write_file` retries `ERROR_ACCESS_DENIED` writes after `lock_partition` locks the affected volume or partitions.

`lseek` supports `SEEK_SET`, `SEEK_CUR`, and `SEEK_END` within `drive_size`. It accounts for unread bytes in the buffer when reporting current position, allows seeks within the active buffer by moving `devbufstart`, otherwise invalidates the buffer, seeks to the sector-aligned offset, and performs a small read to position exactly inside a sector. Seeking clears the end-of-media state.

`close` delegates raw-device close and releases locked partition handles when the shared reference count reaches zero. `dup` increments the partition lock reference count after duplicating the raw handler.

## Dependencies
- Windows storage ioctls including `IOCTL_DISK_GET_DRIVE_GEOMETRY_EX`, `IOCTL_DISK_GET_DRIVE_GEOMETRY`, `IOCTL_DISK_GET_PARTITION_INFO_EX`, `IOCTL_DISK_GET_PARTITION_INFO`, `IOCTL_DISK_GET_DRIVE_LAYOUT_EX`, `IOCTL_DISK_UPDATE_PROPERTIES`, `FSCTL_LOCK_VOLUME`, and `FSCTL_ALLOW_EXTENDED_DASD_IO`.
- NT file-position APIs via `NtQueryInformationFile` and Win32 `SetFilePointerEx`, `ReadFile`, `WriteFile`, and `DeviceIoControl`.
- Cygwin raw-device base class state, device major/minor numbering, heap allocation helpers, errno conversion, path/name helpers, and block ioctl constants from `cygwin/rdevio.h`, `cygwin/hdreg.h`, and `cygwin/fs.h`.

## Integration Points
- This handler supplies Linux-like block-device behavior for Cygwin device nodes backed by Windows raw devices.
- `fhandler_dev_raw` provides the base open/close/dup/ioctl machinery, while this file specializes sector alignment, geometry, and block ioctls.
- Partition locking interacts with Windows volume access rules so raw whole-disk writes can succeed when affected partitions can be locked.
- Linux tools can query geometry and size through `HDIO_GETGEO`, `BLKGETSIZE`, `BLKGETSIZE64`, `BLKSSZGET`, `BLKIOMIN`, `BLKIOOPT`, `BLKPBSZGET`, `BLKALIGNOFF`, and `BLKRRPART`.

## Risks
- Unaligned read-modify-write depends on correct sector-size and file-position accounting; mistakes can overwrite neighboring bytes.
- Whole-disk writes require identifying every affected partition and locking it; unsupported layouts, too many partitions, or lock failures can leave writes rejected.
- End-of-media errors are mapped to partial I/O or `ENOSPC`; inconsistent driver behavior can make EOF-like conditions hard to distinguish from real errors.
- `O_DIRECT` bypasses buffering and assumes caller/device alignment constraints are satisfied elsewhere.
- Geometry and partition ioctls differ across floppy, disk, and partition devices, so fallback paths are important.

## Test/Build Signals
- Block-device tests should cover geometry queries, whole-disk and partition open, size ioctls, sector-size ioctls, and partition reread.
- I/O tests should cover aligned and unaligned reads/writes, writes smaller than a sector, seeks inside buffered data, `SEEK_END`, direct mode, and end-of-media behavior.
- Raw write tests should exercise `ERROR_ACCESS_DENIED` retry paths and partition locking on whole-disk descriptors.
- Dup/close tests should verify partition-lock reference counts and handle cleanup.
- Builds need Windows storage structures, Cygwin block ioctl constants, and raw-device major/minor definitions.
