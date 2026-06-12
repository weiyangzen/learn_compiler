# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/zero.cc

## Purpose

`zero.cc` implements the simple `/dev/zero` behavior and shares the write path with `/dev/full` through a device check. Reads fill the caller's buffer with zero bytes; writes either discard data successfully or fail with no-space for `FH_FULL`.

## Important APIs/Data Structures

- `fhandler_dev_zero` derives from `fhandler_base`.
- `read(void *ptr, size_t& len)` uses `memset` to zero exactly the requested length.
- `write(const void *, size_t len)` returns `len` for normal zero-like devices and returns `-1` with `ENOSPC` when `get_device() == FH_FULL`.

## Control Flow

Construction performs only base initialization. Reads do not allocate or consult external state; they leave `len` as the number of zero bytes produced. Writes inspect the device id: `/dev/full` reports `ENOSPC`, while `/dev/zero` accepts and discards all bytes.

## Dependencies

The file depends on the fhandler base class, device ids such as `FH_FULL`, Cygwin errno helpers, and standard memory operations.

## Integration Points

This handler plugs into Cygwin's device table for zero/full-like character devices and is used by generic read/write syscall paths through the fhandler virtual methods.

## Risks

The implementation assumes the caller has already validated the user buffer and length. Since reads blindly call `memset`, bad pointers must be handled by outer syscall protection. The write path's `/dev/full` behavior depends entirely on the device id assigned to the handler.

## Test/Build Signals

Runtime coverage should include reading different lengths from `/dev/zero`, zero-length reads, writing to `/dev/zero` returning the requested length, writing to `/dev/full` returning `ENOSPC`, and ensuring no text/binary translation affects data.
