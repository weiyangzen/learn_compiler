# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memmove-arm.S

Purpose: Implements ARM-state `__aeabi_memmove` for non-softfp configurations selected by `aeabi_memmove-soft.S`.

Important APIs/data structures: Exports `__aeabi_memmove` and aliases `__aeabi_memmove4`/`__aeabi_memmove8`. Uses only volatile core registers (`r0`-`r3`, `ip`, `lr`) to satisfy AEABI rules.

Control flow: It compares destination and source ranges. Non-overlap or forward-safe moves copy bytes forward; destructive overlap copies bytes backward from the end. Zero count exits immediately.

Dependencies: Included through `aeabi_memmove-soft.S`; uses ARM unified syntax and `ASM_ALIAS`.

Integration points: Provides the ARM instruction-set body for the AEABI helper when FP-register-preserving constraints prevent a simple C alias to `memmove`.

Risks: Overlap detection must be exact; bytewise implementation favors correctness over speed.

Test/build signals: Non-softfp ARM-state builds should resolve AEABI memmove aliases and pass overlapping move tests.
