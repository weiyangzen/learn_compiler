# Research: sources/newlib-cygwin/newlib/libc/stdio64/ftello64.c

## Purpose
`ftello64.c` computes the logical large-file position of a stdio stream, including adjustments for buffered reads, ungetc data, and buffered writes.

## Important APIs/Data Structures
`_ftello64_r(struct _reent *, FILE *)` and optional `ftello64(FILE *)` are exported. The key state is `__SL64`, `_seek64`, `__SOFF`, `_offset`, `_r`, `_p`, `_bf`, ungetc buffers, `__SRD`, `__SWR`, and `__SAPP`.

## Control Flow
The function falls back to `_ftello_r` for non-`__SL64` streams, initializes and locks large streams, rejects streams without `_seek64`, obtains a base descriptor offset from append-end seek, cached `_offset`, or `SEEK_CUR`, then subtracts buffered unread/ungetc bytes for reads or adds buffered bytes for writes before returning.

## Dependencies
It depends on `stdio.h`, `errno.h`, `local.h`, `_ftello_r`, `CHECK_INIT`, `_newlib_flockfile_*`, `HASUB`, `_REENT_ERRNO`, and the stream's `_seek64` callback.

## Integration Points
It supplies the offset used by `fgetpos64` and by callers that need large-file positions independent of stdio buffering.

## Risks
Buffered offset adjustment is the main correctness risk. Append-mode write streams force a seek to end when buffered data exists, which can fail. Non-large streams silently use the 32-bit/normal tell path.

## Test/Build Signals
Tests should check positions after partial buffered reads, ungetc, buffered writes, append-mode writes, non-seekable streams, and non-large-stream fallback.
