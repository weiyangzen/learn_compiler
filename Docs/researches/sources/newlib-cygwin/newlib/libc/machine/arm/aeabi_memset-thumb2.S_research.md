# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memset-thumb2.S

Purpose: Implements Thumb-2 `__aeabi_memset`.

Important APIs/data structures: Exports `__aeabi_memset` and aliases via the dispatcher. Uses `arm_asm.h` helpers and AEABI argument order.

Control flow: Similar to the ARM and Thumb-1 implementations: align, replicate fill byte, perform bulk stores, and handle trailing bytes with Thumb-2 conditional instruction sequences.

Dependencies: Includes `arm_asm.h`; selected by `aeabi_memset-soft.S` under `__thumb2__` and non-softfp.

Integration points: Provides the Thumb-2 body for compiler-emitted AEABI memset calls.

Risks: Must not clobber registers outside AEABI helper allowances; argument order remains the key integration hazard.

Test/build signals: Thumb-2 non-softfp builds with values, zero count, unaligned destination, and alias tests.
