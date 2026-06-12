# Research: sources/newlib-cygwin/newlib/libc/iconv/lib/iconv.c

## Purpose
Implements the public and reentrant iconv entry points: `iconv_open`, `iconv`, `iconv_close`, `_iconv_open_r`, `_iconv_r`, and `_iconv_close_r`.

## Important APIs/data structures
The central descriptor is `iconv_conversion_t`, containing a handler table pointer and conversion-specific data. Public `iconv_t` values are cast to this structure. The code recognizes only `_iconv_null_conversion_handlers` and `_iconv_ucs_conversion_handlers`.

## Control flow
`iconv_open` delegates to `_iconv_open_r`, resolves both encoding names, allocates a descriptor, selects null conversion for identical names or UCS-based conversion otherwise, opens handler data, frees resolved names, and returns the descriptor. `_iconv_r` validates the descriptor, handles reset or shift-state queries when `inbuf` is null, validates nonempty input and output space, and dispatches to the handler's `convert`. `_iconv_close_r` validates, closes handler data, frees the descriptor, and returns the close result.

## Dependencies
Depends on `_ansi.h`, `reent.h`, `sys/types.h`, `errno.h`, `string.h`, `stdlib.h`, `iconv.h`, `wchar.h`, `sys/iconvnls.h`, `local.h`, `conv.h`, and `ucsconv.h`.

## Integration points
Name resolution comes from `aliasesi.c`; conversion engines come from `nullconv.c` and `ucsconv.c`. Public declarations are in `include/iconv.h`. NLS support uses the same descriptors through `iconvnls.c`.

## Risks
If allocation of `ic` fails after resolving both names, the code returns without freeing the resolved strings, which is a small allocation-failure leak. `_iconv_r` treats zero input bytes as `EINVAL`, which is stricter than some iconv implementations. Descriptor validation relies on handler table pointer identity.

## Test/build signals
Tests should cover null conversion, different-encoding conversion, bad descriptors, empty input, null reset calls for stateful and stateless conversions, output exhaustion, invalid encoding aliases, and `_REENT_ONLY` builds where public wrappers are omitted.
