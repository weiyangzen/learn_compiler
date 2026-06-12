# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/cesbi.h

## Purpose

`cesbi.h` is the generated internal header that turns requested iconv encodings into CES converter enable macros and declares the enabled converter handler tables.

## Important APIs and Data Structures

- `_ICONV_FROM_ENCODING_*` macros enable `ICONV_TO_UCS_CES_*` converter directions.
- `_ICONV_TO_ENCODING_*` macros enable `ICONV_FROM_UCS_CES_*` converter directions.
- Declared handler symbols use `iconv_to_ucs_ces_handlers_t` and `iconv_from_ucs_ces_handlers_t`.
- The header includes `cesdeps.h` so dependent converters, such as EUC requiring table and ASCII handlers, are also enabled.

## Control Flow

The header evaluates large preprocessor condition sets for each CES family. If any encoding in a family is requested for input, the matching to-UCS converter macro is defined. If any encoding is requested for output, the matching from-UCS converter macro is defined. After dependency expansion and NLS support inclusion, the header conditionally declares extern handler objects for all active converter directions.

## Dependencies

It includes `<newlib.h>`, `<_ansi.h>`, `../lib/encnames.h`, `../lib/ucsconv.h`, `cesdeps.h`, and `../lib/iconvnls.h`. It depends on generated encoding macros from configuration and on converter implementations that define the declared symbols.

## Integration Points

Every CES converter source includes this header to learn whether it should compile its implementation. `cesbi.c` uses the same macros to build registries of enabled converters, so this header is the central compile-time switchboard for iconv CES support.

## Risks

Macro direction naming is easy to confuse: "from encoding" means the CES must convert to UCS, while "to encoding" means the CES must convert from UCS. Missing dependency expansion can leave wrapper converters without the lower-level handlers they call. Generated declarations must stay consistent with source inclusion in `Makefile.inc`.

## Test and Build Signals

Preprocessor inspection with selected encodings should show the expected `ICONV_TO_UCS_CES_*` and `ICONV_FROM_UCS_CES_*` macros. Link tests should include table encodings, EUC encodings, UCS fixed-width encodings, and NLS-related configurations.
