# Research: sources/valgrind/memcheck/tests/amd64/xsave-avx.c

## Purpose
This AVX test validates `XSAVE` and `XRSTOR` behavior for x87, SSE, and AVX state across all low three-bit requested-feature masks and XSTATE_BV combinations.

## Important APIs/Data Structures
Key items include `XSAVE_AREA_SIZE`, vector constants, custom non-vectorized `my_memset`/`my_memcpy`, aligned allocation helper, `do_xsave`, `do_xrstor`, `do_setup_then_xsave`, `cpuid`, `xgetbv`, `check_for_xsave`, `test_xsave`, and `test_xrstor`.

## Control Flow
`main` checks CPU/OS support for XSAVE/AVX via CPUID and XGETBV, then dumps XSAVE images for RFBM 0..7. It then tests XRSTOR for 64 combinations of `xstate_bv` and `rfbm` by restoring from prepared images and saving the resulting state for display.

## Dependencies
It depends on AVX and XSAVE CPU support, `tests/malloc.h`, amd64 x87/SSE/AVX assembly, and aligned 64-byte buffers. The Makefile builds it only under `BUILD_AVX_TESTS`.

## Integration Points
Registered as `xsave-avx` in the amd64 AVX test set. It validates Valgrind/VEX state save/restore modeling for extended processor state.

## Risks
The test exits if hardware/OS support is missing. FP low bits can vary, so an argument hides selected 80-bit FP bytes. The custom memory routines prevent accidental XMM/YMM clobbering.

## Test/Build Signals
Expected stderr contains stable XSAVE and XRSTOR byte dumps for supported AVX/XSAVE environments.
