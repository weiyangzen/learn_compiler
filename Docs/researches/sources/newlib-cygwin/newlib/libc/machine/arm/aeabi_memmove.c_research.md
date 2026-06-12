# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memmove.c

Purpose: Provides softfp C AEABI `memmove` helpers and defers non-softfp cases to assembly.

Important APIs/data structures: Defines `__aeabi_memmove` and aliases `__aeabi_memmove4`/`__aeabi_memmove8` when `__SOFTFP__` is defined.

Control flow: In softfp builds, calls standard `memmove(dest, source, n)`. In non-softfp builds, emits no body because `aeabi_memmove-soft.S` owns the symbol.

Dependencies: Includes `<stddef.h>` and `<_ansi.h>`; guard must match `aeabi_memmove-soft.S`.

Integration points: Supplies compiler-emitted AEABI memmove symbols while respecting FP-register preservation requirements.

Risks: Incorrect guard pairing can violate AAPCS helper clobber rules or create duplicate symbols.

Test/build signals: Build softfp and non-softfp variants; verify overlap behavior and alias resolution.
