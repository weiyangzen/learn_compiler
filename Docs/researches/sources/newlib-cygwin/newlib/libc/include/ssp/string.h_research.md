# Research: sources/newlib-cygwin/newlib/libc/include/ssp/string.h

## Purpose
This header supplies fortified wrappers for memory and string copying/filling functions.

## Important APIs/data structures
It declares checked helpers such as `__memcpy_chk`, `__memmove_chk`, `__mempcpy_chk`, `__memset_chk`, `__stpcpy_chk`, `__strcat_chk`, `__strcpy_chk`, `__strncat_chk`, and `__strncpy_chk`. It macro-wraps `memcpy`, `memmove`, `mempcpy`, `memset`, `stpcpy`, `stpncpy`, `strcpy`, `strcat`, `strncpy`, and `strncat`.

## Control flow
When fortify is enabled, macros choose between builtin checked calls and inline checked helpers based on whether destination object size is known. Feature visibility gates GNU and POSIX functions.

## Dependencies
It includes `<sys/cdefs.h>` and `<ssp/ssp.h>`, and depends on compiler checked builtins.

## Integration points
`string.h` includes this file when `__SSP_FORTIFY_LEVEL > 0`. It is the central fortify layer for high-risk byte and string writes.

## Risks
Macro replacement can affect function pointers and unusual uses of function names. Destination object-size inference can be imprecise for dynamic allocations or subobjects.

## Test/build signals
Tests should compile with fortify enabled and verify overflows in copy, concatenate, and memset calls are caught while valid dynamic and static buffer operations still work.
