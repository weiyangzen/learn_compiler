# Research: sources/newlib-cygwin/newlib/libc/stdlib/mbtowc_r.c

## Purpose

`mbtowc_r.c` is the locale-sensitive multibyte-to-wide-character backend used by the stdlib conversion family.

## Important APIs/Data Structures

- `_mbtowc_r(struct _reent *r, wchar_t *pwc, const char *s, size_t n, mbstate_t *state)` dispatches to the active `__MBTOWC` backend.
- `__ascii_mbtowc()` handles the baseline single-byte path.
- Conditional helpers implement ISO-8859 variants, code-page variants, UTF-8, Shift-JIS, EUC-JP, JIS, and other enabled encodings.
- `JIS_STATE`, `JIS_CHAR_TYPE`, and `JIS_ACTION` tables model stateful JIS decoding when enabled.

## Control Flow

The top-level `_mbtowc_r()` calls `__MBTOWC`, which resolves to the selected locale backend. Simple single-byte decoders map bytes directly or through conversion tables. Stateful/multibyte decoders validate leading/trailing bytes, return `-2` for incomplete input where appropriate, set `EILSEQ` for invalid sequences, update `mbstate_t` for shift states, and write a dummy destination when `pwc == NULL`.

## Dependencies

`locale.h`, `mbctype.h`, `wchar.h`, `string.h`, `errno.h`, and `local.h` provide locale selection, byte classifiers, wide types, error reporting, and backend macro wiring.

## Integration Points

All public multibyte APIs in this group ultimately depend on this backend through `__MBTOWC` or `_mbrtowc_r()`. Locale configuration determines which decoder is active at runtime or compile time.

## Risks

- Encoding tables and byte-range checks are easy to break at boundary values.
- Stateful encodings overload `mbstate_t.__count`; this must remain compatible with `mbsinit()` and reset paths.
- Conditional compilation creates many decoder combinations that can go untested.
- Invalid and incomplete sequences must be distinguished correctly for restartable callers.

## Test/Build Signals

Tests should cover ASCII, UTF-8, each enabled ISO/code-page table, Shift-JIS, EUC-JP, JIS escape sequences, null/reset calls, null destination, incomplete sequences, invalid bytes with `EILSEQ`, and state reuse across calls.
