# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/ucsconv.c

## Purpose
Implements the generic UCS-pivot conversion engine used for all non-identical iconv conversions. It converts one source character to UCS and then converts UCS to the target encoding.

## Important APIs/data structures
Defines `_iconv_ucs_conversion_handlers`. Private conversion state is `iconv_ucs_conversion_t`, holding `to_ucs` and `from_ucs` CES descriptors. A static `fake_data` provides non-null state for stateless CES handlers with no init callback.

## Control flow
Open allocates state, searches `_iconv_to_ucs_ces` for the source encoding and `_iconv_from_ucs_ces` for the target encoding, initializes both handlers, and returns state. Convert loops while input remains, saving input position, converting to UCS, mapping bad sequence to `EINVAL` and invalid character to `EILSEQ`, optionally redirecting output to a scratch buffer for no-save mode, converting from UCS, rolling back input on no output space, and replacing unmappable characters with `DEFAULT_CHARACTER` unless fail mode is set. Close calls both CES close handlers and frees state.

## Dependencies
Depends on `_ansi.h`, `reent.h`, `sys/types.h`, `errno.h`, `stdlib.h`, `string.h`, `local.h`, `conv.h`, and `ucsconv.h`.

## Integration points
Selected by `iconv.c` for all non-identity conversions. It relies on generated or linked CES arrays declared in `ucsconv.h` and on individual CES handler tables from files such as UTF-8, UTF-16, UCS-4, and US-ASCII.

## Risks
The error cleanup path only closes `to_ucs` if initialized; if `from_ucs` initialization succeeds and a later failure is added, cleanup must stay correct. `ICONV_DONT_SAVE_BIT` redirects only the local `outbuf` pointer, while `outbytesleft` is still the caller's value, so no-save mode can decrement the caller's output-space count. Replacement character conversion failure is treated as `E2BIG`, even if the target encoding cannot represent `?`.

## Test/build signals
Tests should cover successful two-stage conversions, unknown source or target encoding, source invalid sequence, target unmappable replacement and fail mode, rollback on `E2BIG`, no-save NLS conversion, and state getter/setter forwarding.
