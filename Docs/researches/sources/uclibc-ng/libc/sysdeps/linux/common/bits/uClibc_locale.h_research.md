# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/uClibc_locale.h
## Purpose
Defines uClibc locale mode switches, locale data structures, and ctype/collate/message integration hooks.

## Important APIs/Data Structures
Important structures include locale object/table descriptors, category masks, `__locale_t`-related storage, and macros controlled by locale and wchar configuration.
Notable symbols/macros detected in this file:
- `__uclibc_locale_struct`
- `lconv`
- `_UCLIBC_LOCALE_H`
- `__LOCALE_C_ONLY`
- `__XL_NPP`
- `__LOCALE_PARAM`
- `__LOCALE_ARG`
- `__NL_ITEM_CATEGORY_SHIFT`
- `__NL_ITEM_INDEX_MASK`
- `__LC_CTYPE`
- `__LC_NUMERIC`
- `__LC_MONETARY`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- `stddef.h`
- `stdint.h`
- `bits/uClibc_touplow.h`
- `bits/uClibc_locale_data.h`
- uClibc hidden symbol/alias machinery

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
- Locale/ctype tests should cover C locale, enabled locale tables, UTF-8/wchar paths, and disabled-feature builds.
