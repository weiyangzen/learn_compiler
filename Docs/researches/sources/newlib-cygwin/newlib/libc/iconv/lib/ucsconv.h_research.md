# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/ucsconv.h

## Purpose
Defines the CES handler interfaces and registry structures for UCS-based iconv conversion.

## Important APIs/data structures
Defines sentinel values `ICONV_CES_NOSPACE`, `ICONV_CES_INVALID_CHARACTER`, `ICONV_CES_BAD_SEQUENCE`, and `DEFAULT_CHARACTER`. Declares `iconv_to_ucs_ces_handlers_t`, `iconv_from_ucs_ces_handlers_t`, descriptor structs, `iconv_ucs_conversion_t`, registry entries `iconv_to_ucs_ces_t` and `iconv_from_ucs_ces_t`, plus external arrays `_iconv_to_ucs_ces` and `_iconv_from_ucs_ces`.

## Control flow
No executable flow, but the callback contracts define how each CES must advance buffers, report invalid input, report incomplete input, and report output exhaustion.

## Dependencies
Depends on `_ansi.h`, `reent.h`, `sys/types.h`, `wchar.h`, and `local.h`.

## Integration points
Individual CES modules implement these handler tables. `ucsconv.c` consumes the registry arrays and callback contracts. `iconv.c` reaches CES modules through the generic handler abstraction.

## Risks
The sentinel values are negative integers cast through unsigned `size_t` or `ucs4_t`, so comparisons must use the same cast pattern shown in the implementation. The comments call `ICONV_CES_BAD_SEQUENCE` both incomplete/invalid sequence and no corresponding destination character in different places, so implementers must follow actual usage in `ucsconv.c`.

## Test/build signals
Compile checks should validate handler table field order. Converter tests should confirm each sentinel value is mapped consistently to `E2BIG`, `EILSEQ`, or `EINVAL` through public iconv.
