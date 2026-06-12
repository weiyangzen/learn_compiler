# Research: sources/newlib-cygwin/newlib/libc/include/string.h

## Purpose
This public header declares C string and memory functions, locale-aware variants, POSIX/BSD extensions, and optional fortify wrappers.

## Important APIs/data structures
It declares `memchr`, `memcmp`, `memcpy`, `memmove`, `memset`, `strcat`, `strchr`, `strcmp`, `strcoll`, `strcpy`, `strcspn`, `strerror`, `strlen`, `strncat`, `strncmp`, `strncpy`, `strpbrk`, `strrchr`, `strspn`, `strstr`, `strtok`, `strxfrm`, reentrant and locale variants, `strdup`, `strndup`, `stpcpy`, `mempcpy`, `timingsafe_*`, and other extensions.

## Control flow
Feature visibility gates POSIX, BSD, GNU, and locale-specific declarations. It includes `<strings.h>` for BSD legacy functions under the appropriate profile and includes SSP wrappers when fortify is enabled.

## Dependencies
It includes `"_ansi.h"`, `<sys/reent.h>`, `<sys/cdefs.h>`, `<sys/features.h>`, `<stddef.h>`, `<sys/_locale.h>`, conditional `<strings.h>`, `<sys/string.h>`, and optional `<ssp/string.h>`.

## Integration points
Almost all libc and application code relies on this API. Locale-aware functions integrate with `locale_t`, while reentrant error functions integrate with `_reent`.

## Risks
Macro fortification can affect function pointer uses. Overlap rules differ between `memcpy` and `memmove`, and string functions remain common buffer-overflow surfaces.

## Test/build signals
Tests should cover memory overlap behavior, locale collation/transformation, tokenization, error strings, duplication allocation, timing-safe comparisons, and fortify checks.
