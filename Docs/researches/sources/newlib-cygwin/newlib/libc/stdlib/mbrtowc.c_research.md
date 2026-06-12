# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbrtowc.c

## Purpose

`mbrtowc.c` implements restartable multibyte-to-wide-character conversion for both reentrant and public APIs.

## Important APIs/Data Structures

- `_mbrtowc_r(struct _reent *ptr, wchar_t *pwc, const char *s, size_t n, mbstate_t *ps)` is the reentrant implementation.
- `mbrtowc(wchar_t *pwc, const char *s, size_t n, mbstate_t *ps)` is the public wrapper.
- `_tls_mbrtowc_state` is used when thread-local reentrant state is enabled.

## Control Flow

The implementation chooses a persistent conversion state when `ps == NULL`, treats `s == NULL` as conversion of an empty string for reset semantics, calls `__MBTOWC`, and maps a backend `-1` to `(size_t)-1` with `EILSEQ` while clearing the state count. Otherwise it returns the backend byte count, including `0` for NUL and `(size_t)-2` for incomplete sequences.

## Dependencies

`local.h` supplies `__MBTOWC`; `reent.h` supplies `_REENT` and state macros; `errno.h` supplies `EILSEQ`; `string.h` and wide-character headers support conversion declarations.

## Integration Points

`mbrlen`, `mbsrtowcs`, and `mbsnrtowcs` build on this behavior. The backend selected in `mbtowc_r.c` provides locale-specific decoding.

## Risks

- State reset on invalid sequences must not corrupt caller-managed state beyond the specified failure behavior.
- The optimized public path duplicates `_mbrtowc_r` logic, so fixes must keep both paths equivalent.
- Thread-local and reentrancy-object state modes need separate coverage.

## Test/Build Signals

Tests should cover ASCII, NUL, `s == NULL`, `n == 0`, incomplete multibyte input, invalid input with `errno == EILSEQ`, explicit `mbstate_t`, implicit state, and size-optimized builds.
