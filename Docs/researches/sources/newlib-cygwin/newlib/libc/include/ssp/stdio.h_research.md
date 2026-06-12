# Research: sources/newlib-cygwin/newlib/libc/include/ssp/stdio.h

## Purpose
This header adds fortified wrappers for selected stdio input and formatting functions.

## Important APIs/data structures
It declares checked helper symbols `__sprintf_chk`, `__vsprintf_chk`, `__snprintf_chk`, `__vsnprintf_chk`, and `__gets_chk`. Fortified macros/wrappers cover `sprintf`, `vsprintf`, `snprintf`, `vsnprintf`, `gets`, `fgets`, `fgets_unlocked`, `fread`, and `fread_unlocked`.

## Control flow
When `__SSP_FORTIFY_LEVEL > 0`, format functions route to compiler `__builtin___*_chk` helpers and inline wrappers check destination buffer sizes before calling real stdio functions.

## Dependencies
It includes `<ssp/ssp.h>` and assumes stdio types such as `FILE` and `__va_list` are already visible through the including stdio header.

## Integration points
`stdio.h` includes this file at the end when fortify is enabled. It protects common buffer-writing and buffer-reading stdio calls.

## Risks
The wrappers depend on correct object-size inference. `fread` multiplies size by count, so overflow in that multiplication is a potential edge case if not handled by surrounding compiler diagnostics.

## Test/build signals
Compile fortified stdio calls with known small buffers and verify diagnostics or runtime aborts. Normal-size calls should inline cleanly and link to real stdio implementations.
