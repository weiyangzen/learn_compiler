# Research: sources/uclibc-ng/include/wctype.h

## Purpose
Declares wide-character classification and case-mapping interfaces for ISO C99, X/Open, GNU, and xlocale modes.

## Important APIs/Data Structures
Defines or imports `wint_t and WEOF`, `typedefs wctype_t and wctrans_t as unsigned int`, `defines _ISw* bit masks`, `and declares isw*`, `wctype`, `iswctype`, `towlower`, `towupper`, `wctrans`, `and towctrans. GNU/xlocale mode adds _l variants such as iswspace_l`, `towupper_l`, `and towctrans_l`.

## Control Flow
The header has a partial mode for `__need_iswxxx`, used by other headers that need only classification declarations. Full mode then exposes mapping functions and locale-specific variants under feature gates.

## Dependencies
Depends on `features.h`, `bits/types.h`, `stddef.h`, `and conditionally xlocale.h. It requires __UCLIBC_HAS_WCHAR__` and errors out when wide-char support is disabled.

## Integration Points
Used directly by applications and indirectly by `<wchar.h>` for X/Open compatibility. Hidden prototypes connect classification and mapping functions to libc internals.

## Risks
The scalar representation of `wctype_t` and `wctrans_t` differs from glibc comments, so ABI compatibility must be maintained within uClibc-ng's implementation. Partial include guards can easily cause missing or duplicate declarations.

## Test/Build Signals
Compile tests should exercise direct inclusion, inclusion through `<wchar.h>`, GNU/xlocale variants, and disabled wide-character builds. Runtime tests should validate ASCII, locale-specific classes, and case conversion mappings.
