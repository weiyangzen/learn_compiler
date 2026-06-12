# Research: sources/newlib-cygwin/newlib/libc/machine/arm/memcpy-armv7m.S

Purpose: Implements optimized `memcpy` for ARMv7-M style targets.

Important APIs/data structures: Exports `memcpy`; defines tunable block sizes `__OPT_BIG_BLOCK_SIZE` and `__OPT_MID_BLOCK_SIZE`, plus unroll macros for big and mid blocks.

Control flow: The function handles unaligned support if available, copies big and mid blocks with unrolled loads/stores, falls back to word-by-word and byte tails, and has explicit source-misaligned paths that reconstruct aligned words with shifts.

Dependencies: Includes `arm_asm.h`; selected by `memcpy.S` for ARMv7-M performance builds and depends on `__ARM_FEATURE_UNALIGNED`, `__ARM_ARCH_7EM__`, and endian macros.

Integration points: Standard libc `memcpy` for M-profile targets; `memcpy-stub.c` provides size fallback.

Risks: Misaligned-copy reconstruction and big-endian shift direction are the main correctness hazards.

Test/build signals: ARMv7-M and ARMv7E-M builds; tests for every source/destination alignment combination and counts around big/mid block thresholds.
