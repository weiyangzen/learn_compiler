# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbsnrtowcs.c

## Purpose

`mbsnrtowcs.c` implements bounded restartable conversion from a multibyte string buffer to wide characters.

## Important APIs/Data Structures

- `_mbsnrtowcs_r(struct _reent *r, wchar_t *dst, const char **src, size_t nms, size_t len, mbstate_t *ps)` is the reentrant worker.
- `mbsnrtowcs(wchar_t *dst, const char **src, size_t nms, size_t len, mbstate_t *ps)` is the public wrapper.

## Control Flow

The function chooses persistent state if needed, switches to a temporary source pointer for length-only mode (`dst == NULL`), then loops until `len` wide characters are produced or `nms` bytes are consumed. Each iteration calls `_mbrtowc_r()`, advances `*src` and counters for complete characters, returns early for incomplete input, sets `*src = NULL` on NUL, or reports `EILSEQ` on invalid input.

## Dependencies

`_mbrtowc_r()` provides per-character decoding. Reentrancy and error handling come from `reent.h` and `errno.h`; wide-character types come from `wchar.h`.

## Integration Points

`mbsrtowcs.c` delegates to this file with an unbounded byte count. Public conversion APIs depend on its pointer-update rules for restartable operation.

## Risks

- `dst == NULL` must not update the caller's `src` pointer.
- Incomplete input returns the number converted so far and advances to the byte limit, which callers must handle correctly.
- The function returns `max` after filling the output buffer; this must equal the number requested even when `dst == NULL` changed `len` internally.

## Test/Build Signals

Tests should cover bounded byte counts, bounded output counts, length-only mode, embedded NUL, invalid input, incomplete final character, explicit and implicit state, and `src` pointer updates.
