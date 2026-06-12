# Research: sources/valgrind/memcheck/tests/x86/fxsave.c

## Purpose
This test validates x86 `fxsave`/`fxrstor` behavior for x87, XMM, and MXCSR state under Valgrind.

## Important APIs and Data Structures
It defines constant 128-bit vectors `vec0`, `vec1`, and `vecZ`; helpers `do_fxsave`, `do_fxrstor`, `do_zeroise`, `do_setup_then_fxsave`, `isFPLsbs`, and `show`; and three 512-byte aligned buffers allocated with `memalign16`.

## Control Flow
`main` allocates buffers, fills them with `0x55`, saves a configured FP/SSE state to `buf1`, zeroes registers and saves to `buf2`, restores from `buf1` and saves to `buf3`, then prints all three 512-byte images. An optional command-line argument masks least-significant FP bytes for stable expected output.

## Dependencies
The file depends on x86 `fxsave`, `fxrstor`, x87/SSE instructions, `tests/asm.h` symbol helpers, and `tests/malloc.h` aligned allocation.

## Integration Points
The test exercises VEX's FP/SSE state save and restore modeling. The Makefile disables PIE linker behavior for this executable.

## Risks
CPU feature availability, alignment, and platform-specific FXSAVE image details can affect output. Least-significant FP bytes are optionally masked because they are less stable.

## Test/Build Signals
Passing output prints `BEFORE`, `ZEROED`, and `RESTORED` blocks that match `fxsave.stdout.exp`, and the program exits normally.
