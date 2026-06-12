# Research: sources/newlib-cygwin/newlib/libc/machine/arm/memcpy-armv7a.S

Purpose: Provides a high-performance ARMv7-A `memcpy` implementation with optional NEON/VFP acceleration.

Important APIs/data structures: Exports `memcpy` when included by `memcpy.S`; uses register aliases for destination, source, count, temporaries, and optional NEON/VFP block registers.

Control flow: It separates short copies, aligned medium copies, long prefetching loops, and misaligned-source paths. Large blocks are copied with unrolled register or vector transfers; tails are resolved with word and byte stores.

Dependencies: Selected by `memcpy.S` for ARMv7-A performance builds. Depends on ARMv7-A, unaligned support, NEON/VFP/softfp feature macros, and assembler compatibility definitions.

Integration points: Standard libc `memcpy`; AEABI has a separate ARMv7-A helper because this implementation may use FP/NEON registers.

Risks: Uses aggressive unrolling, prefetch, and optional FP/vector registers; must not be used for AEABI helper contexts that forbid those clobbers.

Test/build signals: ARMv7-A builds with NEON, VFP, and softfp variations; memcpy tests across alignment, overlap-undefined cases, and large block sizes.
