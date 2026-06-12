# Research: sources/newlib-cygwin/newlib/libc/stdlib/gdtoa-hexnan.c

## Purpose

`gdtoa-hexnan.c` parses hexadecimal NaN payload text inside gdtoa-style input handling and stores the payload into caller-provided significand words.

## Important APIs/Data Structures

- `hexnan(struct _reent *ptr, const char **sp, const FPI *fpi, __ULong *x0)` scans a parenthesized hexadecimal payload and returns a `STRTOG_*` result.
- `match()` recognizes fixed tokens during the parse.
- `L_shift()` shifts `_Bigint` payload data to align it with the target precision.

## Control Flow

The parser checks the expected opening form, accepts hexadecimal digits into a `_Bigint`, trims or left-aligns the payload according to `fpi->nbits`, copies words into the caller's output buffer, and advances `*sp` only when a valid payload form is consumed. Invalid or empty forms fall back to the ordinary NaN handling path.

## Dependencies

`mprec.h` and `gdtoa.h` provide `_Bigint`, `FPI`, allocation helpers, `__get_hexdig`, and result constants. The code shares the same David Gay multiprecision conventions as `gdtoa-gethex.c`.

## Integration Points

String-to-floating conversion code calls `hexnan()` when recognizing `nan(...)` payloads. The stored words become the implementation-defined NaN payload later assembled into float, double, or long double storage.

## Risks

- NaN payload width varies by target format, so `fpi->nbits` and word copying must match the caller's destination.
- Malformed payloads must not over-advance the input pointer.
- Large payloads exercise `_Bigint` allocation, left shifts, truncation, and cleanup.

## Test/Build Signals

Tests should include plain `nan`, valid `nan(0x...)` payloads, payloads wider than the destination precision, malformed parentheses, zero payloads, and allocation-failure instrumentation if available.
