# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memset-soft.S

Purpose: Selects the assembly implementation of `__aeabi_memset` for non-softfp ARM builds.

Important APIs/data structures: Defines `ASM_ALIAS` and includes the Thumb-2, Thumb-1, or ARM implementation according to instruction-set macros.

Control flow: Preprocessor dispatch only; emits no code for `__SOFTFP__` builds because the C wrapper handles those.

Dependencies: Depends on `__SOFTFP__`, `__thumb2__`, and `__thumb__`; must match `aeabi_memset.c`.

Integration points: Connects AEABI symbol ownership between C fallback and assembly bodies.

Risks: The selected included file must follow AEABI argument order and clobber constraints.

Test/build signals: Build matrix across ARM/Thumb/Thumb-2 and softfp/non-softfp should produce exactly one `__aeabi_memset`.
