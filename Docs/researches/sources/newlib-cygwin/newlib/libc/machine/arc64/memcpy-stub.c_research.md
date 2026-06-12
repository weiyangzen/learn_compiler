# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/memcpy-stub.c

Purpose: Provides generic `memcpy` when ARC64 assembly does not target the current compiler mode.

Important APIs/data structures: Conditionally includes `../../string/memcpy.c`.

Control flow: Preprocessor-only; includes generic code when neither `__ARC64_ARCH32__` nor `__ARC64_ARCH64__` is defined.

Dependencies: Generic newlib memory implementation and ARC64 ABI defines.

Integration points: Backstop for `memcpy.S`, which contains ARCH32 and ARCH64 variants.

Risks: If a compiler defines unexpected ARC64 mode macros, the stub may hide a missing optimized implementation only by falling back to generic C.

Test/build signals: Nonstandard ARC64 build modes should still link `memcpy`; normal ARCH32/ARCH64 builds should use assembly.
