# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/memcmp-stub.c

Purpose: Supplies generic `memcmp` for ARC64 configurations not handled by the assembly implementation.

Important APIs/data structures: Conditionally includes `../../string/memcmp.c`.

Control flow: Preprocessor selection only. The generic implementation is included under `__ARC64_ARCH32__`; otherwise `memcmp.S` is expected to provide ARCH64 assembly.

Dependencies: Generic newlib `memcmp.c` and ARC64 ABI macros.

Integration points: Paired with `memcmp.S`, which only emits code for `__ARC64_ARCH64__`.

Risks: The ARCH32/ARCH64 split must remain complementary to avoid symbol gaps.

Test/build signals: ARC64 ARCH32 builds should link generic `memcmp`; ARCH64 builds should link assembly `memcmp`.
