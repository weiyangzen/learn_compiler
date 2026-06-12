# Research: sources/uclibc-ng/include/xlocale.h

## Purpose
Defines locale handle types used by GNU-style per-locale APIs.

## Important APIs/Data Structures
The active path includes `bits/uClibc_locale.h`, which provides `__locale_t`, then typedefs `locale_t` to `__locale_t`. A glibc-like `struct __locale_struct` layout exists only in a disabled `#if 0` block.

## Control Flow
The guarded header skips the local opaque struct definition and delegates to uClibc's locale bits header before declaring the POSIX 2008 `locale_t` alias.

## Dependencies
Depends on `bits/uClibc_locale.h` for the concrete or opaque definition of `__locale_t`.

## Integration Points
Included by wide-character and classification headers when xlocale support is enabled, and by any API needing `locale_t` or `__locale_t` parameters.

## Risks
The disabled glibc-compatible struct is documentation, not ABI. Any change in `bits/uClibc_locale.h` affects all `_l` locale APIs. Public code should treat the type as opaque.

## Test/Build Signals
Compile tests should include `<xlocale.h>` directly and through headers declaring `_l` APIs. Runtime behavior belongs to locale creation/use functions outside this file.
