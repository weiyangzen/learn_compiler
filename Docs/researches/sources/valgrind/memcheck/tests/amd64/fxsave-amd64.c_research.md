# Research: sources/valgrind/memcheck/tests/amd64/fxsave-amd64.c

## Purpose
This test validates amd64 `fxsave`/`fxrstor` behavior for x87 and XMM state, including both non-64 and REX.W 64 forms.

## Important APIs/Data Structures
It defines vector constants `vec0`, `vec1`, and `vecZ`, helpers `do_fxsave`, `do_fxrstor`, `do_zeroise`, `do_setup_then_fxsave`, `show`, and `isFPLsbs`. Buffers are 512-byte 16-byte-aligned save areas.

## Control Flow
`main` allocates three aligned buffers, saves initialized FP/SSE state, zeroes registers and saves again, restores from the first image, and saves a restored image. It repeats the sequence for REX.W 0 and REX.W 1 encodings, then prints byte dumps.

## Dependencies
It depends on `config.h`, `tests/asm.h`, `tests/malloc.h`, amd64 x87/SSE assembly, assembler support for `fxsave64` or Valgrind's alternate mnemonic, and no-PIE linking.

## Integration Points
Built by `amd64/Makefile.am` as `fxsave-amd64` and compared to stdout. It tests VEX/Valgrind preservation of floating-point and vector register state.

## Risks
FP least-significant bits can vary, so the program supports suppressing those bytes with an argument. Darwin requires RIP-relative symbol addressing for vector constants.

## Test/Build Signals
Expected output is a stable sequence of `BEFORE`, `ZEROED`, and `RESTORED` save-area dumps for both encodings.
