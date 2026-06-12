# Research: sources/uclibc-ng/include/ctype.h

## Purpose
This header declares and macro-optimizes character classification and case-conversion APIs.

## Important APIs/Data Structures
It declares standard functions such as `isalnum`, `isalpha`, `isdigit`, `tolower`, `and toupper`, `optional isascii/toascii`, `isblank`, `GNU isctype`, `and locale variants such as isalnum_l and tolower_l when enabled. It defines _IS* bit masks`, `__ctype_mask_t`, `__ctype_touplow_t`, `C-locale tables`, `current locale table accessors`, `__isctype`, `and optimized tolower/toupper` macros.

## Control Flow
Runtime classification is table lookup through `__UCLIBC_CTYPE_B`; case conversion either uses inline table lookup for constants/in-domain values or calls the function implementation. Xlocale builds route table access through per-thread locale accessors.

## Dependencies
It depends on `<features.h>`, `<bits/types.h>`, `optional <xlocale.h>`, generated locale support macros, and libc-provided ctype tables.

## Integration Points
This is a core public libc header and also supports internal `_LIBC` fast digit macros. Locale generation and `setlocale` affect the selected ctype tables.

## Risks
Classification macros index tables by `(int)c`; callers must pass EOF or unsigned-char representable values, matching C requirements. Configuration differences for signed ctype affect valid index domains.

## Test/Build Signals
Compile and runtime tests should cover standard ASCII classifications, EOF handling, locale-sensitive table switching, and `_l` variants when `__UCLIBC_HAS_XLOCALE__` is enabled.
