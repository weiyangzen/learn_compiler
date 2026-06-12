# Research: sources/newlib-cygwin/newlib/libc/stdio64/fseeko64.c

## Purpose
`fseeko64.c` implements large-file repositioning for stdio streams, with fallback to normal `fseeko` for non-large streams and optimized seeks within the read buffer.

## Important APIs/Data Structures
`_fseeko64_r(struct _reent *, FILE *, _off64_t, int)` and optional `fseeko64` are the APIs. Important state includes `FILE` flags `__SL64`, `__SAPP`, `__SWR`, `__SRD`, `__SOFF`, `__SOPT`, `__SNPT`, buffers, ungetc storage, `_offset`, `_seek64`, and `struct stat64`.

## Control Flow
The function falls back to `_fseeko_r` if `__SL64` is absent and the offset fits. For large streams it initializes and locks, flushes append writes, verifies `_seek64`, normalizes `SEEK_CUR` by computing the logical stdio position, creates a buffer if needed, optionally performs the `_FSEEK_OPTIMIZATION` path for regular read-only files, and otherwise flushes, calls `_seek64`, clears EOF/ungetc state, and resets read pointers.

## Dependencies
It depends on `stdio.h`, `time.h`, `fcntl.h`, `stdlib.h`, `errno.h`, `sys/types.h`, `sys/stat.h`, `local.h`, `_fseeko_r`, `_fflush_r`, `__smakebuf_r`, `_fstat64_r`, `__srefill_r`, and stdio locking helpers.

## Integration Points
This is the positioning engine used directly by `fsetpos64`, append-mode setup in `fopen64`, and user calls to `fseeko64`. It must align logical stdio buffering with kernel file offsets.

## Risks
Position calculations must account for unread bytes and ungetc data; mistakes desynchronize the application-visible position from the descriptor. Offset overflow is checked only on fallback to non-large streams. The optimized path is guarded carefully because it only applies to regular read streams using `__sseek64`.

## Test/Build Signals
Tests should cover `SEEK_SET`, `SEEK_CUR`, `SEEK_END`, invalid `whence`, non-seekable streams, fallback overflow, seeking inside the current read buffer, append writes, and offsets beyond 2GB.
