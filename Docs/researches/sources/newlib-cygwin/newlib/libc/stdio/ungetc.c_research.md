# Research: sources/newlib-cygwin/newlib/libc/stdio/ungetc.c

## Purpose

`ungetc.c` implements byte pushback for stdio streams. It provides `_ungetc_r()` and `ungetc()`, plus `__submore()`, the helper that grows a stream's ungetc buffer when multiple bytes are pushed back.

## Important APIs and Data Structures

- `__submore(struct _reent *, FILE *)` grows `fp->_ub`.
- `_ungetc_r(struct _reent *, int, FILE *)` is the reentrant pushback implementation.
- `ungetc(int, FILE *)` delegates through `_REENT` when public wrappers are enabled.
- `FILE` fields used here include `_flags`, `_p`, `_r`, `_bf`, `_ub`, `_ubuf`, `_ur`, `_up`, `_w`, and `_lbfsize`.

## Control Flow

`_ungetc_r()` rejects `EOF`, initializes stdio, locks the file, clears `__SEOF`, and ensures the stream is readable. If the stream is read/write but currently writing, it flushes, clears write state, and switches to read state. If an ungetc buffer is already active, it grows the buffer with `__submore()` when full, prepends the byte, and updates `_r`. Otherwise, if the previous byte in the normal buffer matches the pushed byte, it backs `_p` up in place. If neither case applies, it initializes the small reserve `_ubuf` as the active pushback buffer and saves the original read pointer/count in `_up` and `_ur`.

## Dependencies

The file depends on `reent.h`, `stdio.h`, `stdlib.h`, `string.h`, and `local.h`. It uses `_malloc_r`, `_realloc_r`, `_fflush_r`, `CHECK_INIT`, file-lock macros, `HASUB`, and stdio flag definitions.

## Integration Points

Scanner implementations rely on `_ungetc_r()` for one-character lookahead and token rollback. `vfscanf.c` also mirrors part of this logic for string-only integer scanning to avoid dragging in full file I/O.

## Risks

Buffer growth must preserve stack-style ordering and keep `_p` pointing at the same logical pushback position. Transitioning from write to read mode depends on `_fflush_r()` success. Backing up in the main buffer intentionally only happens when the byte matches, which protects const string streams from mutation.

## Test and Build Signals

Runtime signals include pushing back more than one byte, pushback after EOF clearing `__SEOF`, pushback on read/write streams after writes, failure on write-only streams, and preservation of reverse read order. Build signals include `_REENT_ONLY` and allocator failure paths in `__submore()`.
