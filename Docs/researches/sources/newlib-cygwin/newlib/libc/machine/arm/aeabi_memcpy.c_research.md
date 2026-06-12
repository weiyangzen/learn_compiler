# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memcpy.c

Purpose: Provides C fallback AEABI memcpy helpers when the ARMv7-A assembly helper is not selected.

Important APIs/data structures: Defines `__aeabi_memcpy` and aliases `__aeabi_memcpy4`/`__aeabi_memcpy8` to it, except in the ARMv7-A guarded case.

Control flow: If the assembly guard is false, `__aeabi_memcpy(dest, source, n)` declares and calls standard `memcpy(dest, source, n)`.

Dependencies: Includes `<stddef.h>` and `<_ansi.h>`; its preprocessor guard must match `aeabi_memcpy-armv7a.S`.

Integration points: Supplies compiler-emitted AEABI copy symbols for most ARM configurations while avoiding FP-register ABI issues on the special assembly path.

Risks: Guard mismatch with the assembly file can duplicate or omit AEABI symbols.

Test/build signals: Build both guarded and unguarded configurations and verify `__aeabi_memcpy4/8` aliases link and copy correctly.
