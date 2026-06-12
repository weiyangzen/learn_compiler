# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/raw.cc

## Purpose

This file implements `fhandler_dev_raw`, the Cygwin file handler for raw block and tape devices. It adapts POSIX open/stat/ioctl expectations to Windows device handles and manages optional aligned buffering for raw device reads.

## Important APIs and Data Structures

- `fhandler_dev_raw::open(int flags, mode_t)` normalizes raw device opens by forcing binary mode, removing create/truncate flags, rejecting append on non-tape devices, and upgrading write-only opens to read/write.
- `fhandler_dev_raw::fstat(struct stat *buf)` synthesizes character or block device metadata, ownership, link count, block size, and timestamps for non-filesystem devices.
- `fhandler_dev_raw::dup`, `fixup_after_fork`, and `fixup_after_exec` rebuild sector-aligned buffers and reset buffered-read state across descriptor duplication and process transitions.
- `fhandler_dev_raw::ioctl(unsigned int cmd, void *buf)` supports `RDIOCDOP` and `RDIOCGET`, including `RDSETBLK` buffer-size changes and tape `MTSETBLK` forwarding.
- Buffer state fields used here include `devbufalloc`, `devbuf`, `devbufsiz`, `devbufalign`, `devbufstart`, `devbufend`, and `lastblk_to_read`.

## Control Flow

Construction marks the handler as needing fork fixup. Destruction releases the allocated raw-device buffer when buffering is active. Opening first validates flags, then delegates handle creation to `fhandler_base::open`.

The ioctl path branches on raw-device commands. `RDIOCGET` reports current buffer size. `RDIOCDOP` validates the operation structure and handles `RDSETBLK`; tape devices are forwarded to the tape ioctl path, while disk-like devices validate alignment, reject `O_DIRECT`, allocate a new aligned buffer when needed, reset buffer cursors, and restore the previous file offset after resizing.

## Dependencies

The implementation depends on `cygwin/rdevio.h` for raw-device ioctl definitions, `sys/mtio.h` for tape commands, `sys/param.h` for rounding helpers, Cygwin device constants such as `DEV_TAPE_MAJOR`, and the base file-handler implementation in `fhandler.h`. It uses POSIX identity helpers `geteuid` and `getegid`, Cygwin errno conversion helpers, and Windows last-error reporting via `SetLastError`.

## Integration Points

`fhandler_dev_raw` sits under Cygwin's raw-device namespace and delegates unrecognized operations to `fhandler_base`. Its `RDSETBLK` tape path integrates with the tape `MTIOCTOP` ioctl interface. The fork/exec/dup fixups are important because raw-device buffer addresses are process-local even when the underlying device handle is inherited or duplicated.

## Risks

The buffer resizing path allocates before deleting old storage but does not show local handling for allocation failure. Offset preservation around buffer changes depends on `lseek` support for the backing device. The conditions for valid `RDSETBLK` values are subtle: `0` or `1` effectively mean unbuffered I/O, larger values must align with `devbufalign`, and `O_DIRECT` rejects the request. Any mismatch with caller expectations can change performance or raw-device correctness.

## Test and Build Signals

Build signals include successful compilation against `rdevio.h`, tape ioctl definitions, and the fhandler class declarations. Runtime tests should exercise `fstat` for tape and block devices, append rejection, write-only upgrade behavior, `RDIOCGET`, `RDSETBLK` aligned and unaligned values, `O_DIRECT` rejection, and buffer state reset after `dup`, `fork`, and `exec`.
