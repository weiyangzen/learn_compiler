# Research: sources/uclibc-ng/include/iconv.h

## Purpose
`iconv.h` declares the character-set conversion interface and a small libiconv compatibility surface. It lets callers open a conversion descriptor, convert buffers, and close the descriptor.

## Important APIs/data structures
The key type is `iconv_t`, `defined as void *. APIs are iconv_open(const char *tocode`, `const char *fromcode)`, `iconv(iconv_t cd`, `char **inbuf`, `size_t *inbytesleft`, `char **outbuf`, `size_t *outbytesleft)`, `and iconv_close(iconv_t cd). Compatibility symbols include _LIBICONV_VERSION`, `external _libiconv_version`, `and a no-op variadic libiconv_set_relocation_prefix(...)` macro.

## Control flow
Callers open a conversion descriptor for a source and target encoding, repeatedly call `iconv` to consume input and produce output while tracking byte counts, then close the descriptor. Error reporting is expected through return values and `errno`.

## Dependencies
The header includes `<stddef.h>` for `size_t` and uses explicit C++ linkage guards. It does not include `<features.h>`, so it exposes its API unconditionally once the header is available.

## Integration points
Locale, text processing, terminal, and package utilities include this header for encoding conversion. The libiconv compatibility macros help software written for GNU libiconv compile against uClibc-ng.

## Risks
The `void *` descriptor is opaque but ABI-sensitive. The no-op relocation-prefix macro may satisfy build-time checks while omitting behavior expected by standalone libiconv users. Buffer pointer updates are subtle and must match POSIX/iconv expectations.

## Test/build signals
Compile tests should call all three functions and reference `_LIBICONV_VERSION`. Runtime tests should convert a simple ASCII-compatible string, exercise incomplete multibyte input and insufficient output buffer paths, and verify `iconv_close` releases descriptors.
