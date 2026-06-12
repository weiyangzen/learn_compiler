# Research: sources/uclibc-ng/libc/stdlib/__wcstofpmax_l.c

## Purpose

`sources/uclibc-ng/libc/stdlib/__wcstofpmax_l.c` implements or selects floating-point string conversion helpers for narrow and wide strings, locale variants, and range checking.

## Important APIs/Data Structures

Visible functions are `none; compile-time selectors are L___wcstofpmax_l`, `__UCLIBC_DO_XLOCALE; aliases/visibility entries are none. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important data structures include parser cursors`, `__fpmax_t`, exponent/significand accumulators, end-pointer storage, locale decimal-point state, and errno/range flags.

## Control Flow

Macro-selected wrapper files include `_strtod.c` with one `L_*` selector. The shared parser skips whitespace, handles sign, decimal/hex significands, exponent fields, NaN/Inf spellings, rounding/range checks, end-pointer updates, and optional locale-aware decimal parsing.

## Dependencies

Depends on `stdlib.h`, `string.h`, `ctype.h`, `errno.h`, `float limits`, `bits/uClibc_fpmax.h`, locale support, and optional wchar/xlocale feature macros.

## Integration Points

Integrates with `strtod`, `strtof`, `strtold`, wide equivalents, locale-suffixed variants, and integer conversion wrappers that share stdlib parsing conventions.

## Risks

Risks include overflow/underflow errno, rounding around `FLT/DBL/LDBL` limits, hex-float parsing, NaN payload behavior, locale decimal handling, and correct `endptr` on failed matches.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
