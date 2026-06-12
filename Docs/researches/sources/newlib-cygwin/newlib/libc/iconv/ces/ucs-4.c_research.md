# Research: sources/newlib-cygwin/newlib/libc/iconv/ces/ucs-4.c

## Purpose
Implements the UCS-4, UCS-4BE, and UCS-4LE character encoding scheme converters used by newlib iconv when converting to or from the internal UCS representation. The default `ucs_4` spelling is treated as big-endian; BOM handling is explicitly absent.

## Important APIs/data structures
The file exports `_iconv_to_ucs_ces_handlers_ucs_4` and `_iconv_from_ucs_ces_handlers_ucs_4` when the corresponding compile-time feature macros are enabled. Per-converter state is a heap-allocated `int` storing `UCS_4_BIG_ENDIAN` or `UCS_4_LITTLE_ENDIAN`. Conversion functions consume or emit `ucs4_t` values and use `ICONV_CES_INVALID_CHARACTER`, `ICONV_CES_BAD_SEQUENCE`, and `ICONV_CES_NOSPACE` sentinel returns.

## Control flow
Initialization allocates endian state and chooses little-endian only for the normalized `ucs_4le` name. From-UCS conversion rejects surrogates, `0xfffe`, `0xffff`, and values above `0x7fffffff`, checks for four output bytes, byte-swaps as needed, and advances the output pointers. To-UCS conversion requires four input bytes, decodes according to state, validates the same invalid ranges, then advances the input pointers.

## Dependencies
Depends on `cesbi.h`, `_ansi.h`, `reent.h`, `stdlib.h`, `string.h`, `sys/types.h`, `local.h`, `ucsconv.h`, and `endian.h`. Memory allocation uses `_malloc_r` and `_free_r`; byte order is delegated to `ICONV_HTOBEL`, `ICONV_HTOLEL`, `ICONV_BETOHL`, and `ICONV_LETOHL`.

## Integration points
The exported handler tables are selected by `ucsconv.c` through the linked-in CES registry. `iconv.c` reaches them only through the generic conversion handler path. The normalized names must match the aliases and CES registration tables generated elsewhere.

## Risks
The code casts possibly unaligned `unsigned char *` buffers to `ucs4_t *`, which can matter on strict-alignment targets. It supports historic 31-bit UCS-4 values rather than modern Unicode's `0x10ffff` ceiling, so behavior may differ from UTF-16. The `ucs_4` name always being big-endian can surprise callers expecting native endian.

## Test/build signals
Build coverage requires either `ICONV_TO_UCS_CES_UCS_4` or `ICONV_FROM_UCS_CES_UCS_4`. Useful tests include endian round trips for `ucs_4be` and `ucs_4le`, short input returning `EINVAL` through iconv, output exhaustion returning `E2BIG`, and rejection of surrogate/noncharacter boundary values.
