# Research: sources/valgrind/memcheck/tests/ppc64/power_ISA2_05.c

## Purpose

`ppc64/power_ISA2_05.c` validates Valgrind support for selected Power ISA 2.05 instructions in 64-bit mode, including 64-bit parity, floating-point sign copy, `lfiwax`, optional floating double-pair instructions, and reservation loads.

## Important APIs and Data Structures

Important functions are `base256`, `test_parity_instrs`, `test_lfiwax`, `test_double_pair_instrs`, `test_fcpsgn`, `test_reservation`, and `main`. It uses global doubles `foo`, `FRT1`, and `FRT2`, endian-aware `int_pair_t` layout for `lfiwax`, aligned integer arrays, and inline assembly for Power instructions.

## Control Flow

`main` executes reservation, sign-copy, optional double-pair, `lfiwax`, and parity test helpers. Each helper prepares operands, executes instruction sequences through inline assembly, and prints the observed results for comparison with expected stdout.

## Dependencies

It depends on `stdio.h`, `config.h`, GNU C inline assembly, PowerPC 64-bit register constraints, `VGP_ppc64le_linux` for endian layout, and `HAVE_AS_PPC_FPPO` for optional phased-out FP pair instructions.

## Integration Points

The file is built by `ppc64/Makefile.am` and exercised by the ppc64 Valgrind tests. It is primarily a VEX instruction decoding/emulation signal, not a malloc or leak-check test.

## Risks

Endian differences and assembler support can change output or availability. The optional FP pair block must remain guarded because newer CPU-target assembler settings may reject phased-out instructions.

## Test and Build Signals

Expected signals are successful ppc64 compilation and stdout matching the ppc64 expected files, including variants for FP pair support and little-endian formatting.
