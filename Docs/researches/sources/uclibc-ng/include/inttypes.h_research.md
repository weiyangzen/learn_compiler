# Research: sources/uclibc-ng/include/inttypes.h

## Purpose
Provides the ISO C99 `<inttypes.h> interface for format-string macros and maximum-width integer conversion helpers in uClibc-ng. It bridges <stdint.h> integer typedefs with printf`, `scanf`, string, and optional wide-character conversion APIs.

## Important APIs/Data Structures
Exports `PRI* and SCN* macros for fixed`, `least`, `fast`, `max`, `and pointer-width integer types`, `choosing l versus ll prefixes from __WORDSIZE. Defines imaxdiv_t and imaxdiv() plus imaxabs()`, `strtoimax()`, `strtoumax()`, `and`, `with __UCLIBC_HAS_WCHAR__`, `wcstoimax()/wcstoumax()`.

## Control Flow
This is declarative preprocessor flow: width macros are selected first, declarations follow under `__BEGIN_DECLS`, and uClibc internal inline wrappers redirect max-width conversions to `strtol`/`strtoll` family internals depending on word size.

## Dependencies
Includes `<features.h>` and `<stdint.h>`, and conditionally `<stddef.h>` for `wchar_t` materialization.

## Integration Points
Used by libc callers needing portable integer formatting and by IPv6/ICMP headers that require C99 integer types.

## Risks
Wrong `__WORDSIZE` or wchar feature gates would generate ABI-incompatible format macros. Inline conversion redirection must match `intmax_t` width on every architecture.

## Test/Build Signals
Compile tests should exercise `printf("%" PRIdMAX)`, `scanf("%" SCNuPTR)`, `and strtoimax()` on 32-bit and 64-bit builds, with and without wchar support.
