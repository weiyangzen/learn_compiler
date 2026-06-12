# Research: sources/uclibc-ng/libc/stdio/_scanf.c

## Purpose
Monolithic implementation source for scanf-family functions, scan-cookie input abstraction, format parsing, and numeric/string conversion.

## Important APIs/Data Structures
Depending on `L_*`, `defines public wrappers (scanf`, `fscanf`, `sscanf`, `wide variants)`, `vfscanf/vfwscanf`, `scan-cookie helpers`, `__psfs_parse_spec`, `and __psfs_do_numeric; key structures are scan_cookie and psfs_t`.

## Control Flow
Wrappers create `va_list`s and delegate to `vfscanf` variants. The core validates format strings, locks streams, initializes scan cookies, parses each conversion, consumes whitespace/input, stores converted values, and returns match counts or EOF. Numeric conversion has a separate state machine for signs, bases, grouping, floats, NaN/Inf, and exponents.

## Dependencies
Depends on `_stdio.h`, stdlib string-to-number internals, locale, ctype/wctype, wchar support, pthread/stdio_ext when threads are enabled, and float support macros.

## Integration Points
Central input parser for all scanf public APIs and for selector objects that compile individual helpers.

## Risks
High-risk areas include EOF vs matching-failure semantics, positional arguments, scansets, dynamic `%m` allocation, multibyte/wide conversion, locale grouping, and partial ungetc state.

## Test/Build Signals
Tests should cover narrow/wide scanf, `sscanf fake streams`, `integers in all bases`, `floats including hex/NaN/Inf`, `scansets`, `%n`, `assignment suppression`, `%m`, locale grouping, EOF/error distinction, and threaded locking.
