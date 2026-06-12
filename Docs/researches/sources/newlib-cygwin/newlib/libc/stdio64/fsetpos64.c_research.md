# Research: sources/newlib-cygwin/newlib/libc/stdio64/fsetpos64.c

## Purpose
`fsetpos64.c` restores a large-file stream position previously captured in `_fpos64_t` form.

## Important APIs/Data Structures
`_fsetpos64_r(struct _reent *, FILE *, const _fpos64_t *)` and optional `fsetpos64` are exported. It converts the saved `_fpos64_t` to `_off64_t` and delegates to `_fseeko64_r`.

## Control Flow
The worker calls `_fseeko64_r(ptr, iop, *pos, SEEK_SET)`, returns 1 if that call fails, and returns 0 on success.

## Dependencies
It depends on `stdio.h`, `__LARGE64_FILES`, `_fseeko64_r`, `_REENT`, `_fpos64_t`, `_off64_t`, and `SEEK_SET`.

## Integration Points
It is the restore half of `fgetpos64`/`fsetpos64` and uses the same stream repositioning path as direct `fseeko64` calls.

## Risks
All validation, locking, overflow handling, and `errno` setting are delegated to `_fseeko64_r`. Passing an invalid pointer or a stale position from another stream is not independently checked here.

## Test/Build Signals
Tests should pair `fgetpos64` and `fsetpos64` across reads and writes, and should verify failure on non-seekable streams or invalid offsets.
