# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/nullconv.c

## Purpose
Implements the identity conversion used when source and target encoding names are equal after alias resolution.

## Important APIs/data structures
Exports `_iconv_null_conversion_handlers`. Private state is the address of `null_conversion_dummy_data`; no allocation occurs. Conversion copies raw bytes unless `ICONV_DONT_SAVE_BIT` is set.

## Control flow
Open returns dummy data, close returns success, and convert copies the lesser of input bytes and output space. If output space is insufficient, it copies a partial prefix, advances all pointers by that prefix, sets `E2BIG`, and returns `(size_t)-1`.

## Dependencies
Depends on `_ansi.h`, `reent.h`, `sys/types.h`, `errno.h`, `stdlib.h`, `string.h`, `local.h`, and `conv.h`.

## Integration points
Selected by `iconv.c` when resolved `from` and `to` names are identical. NLS conversion can also use it with no-save mode.

## Risks
`null_conversion_get_state` does not write a zero state object, so callers expecting the output parameter to be initialized by every handler may observe stale data. The copy is byte-preserving and performs no validation, which is correct for identity conversion but bypasses encoding-level checks.

## Test/build signals
Tests should cover full-buffer identity conversion, partial copy with `E2BIG`, no-save mode pointer advancement, close idempotence at descriptor level, and stateful queries reporting stateless behavior.
