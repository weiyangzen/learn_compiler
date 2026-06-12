# Research: sources/valgrind/memcheck/tests/ppc32/power_ISA2_05.c

## Purpose

`ppc32/power_ISA2_05.c` validates Valgrind support for selected Power ISA 2.05 instructions in a 32-bit build, including parity, floating-point sign copy, load floating as word algebraic, phased-out floating double-pair instructions when available, and reservation loads.

## Important APIs and Data Structures

Important functions are `base256`, `test_parity_instrs`, `test_lfiwax`, `test_double_pair_instrs`, `test_fcpsgn`, `test_reservation`, and `main`. Data structures include temporary integer arrays, aligned double-pair structs, global `foo`, `FRT1`, and `FRT2`, plus inline assembly for `prtyw`, optionally `prtyd`, `lfiwax`, `lfdp`, `stfdp`, `lfdpx`, `stfdpx`, `fcpsgn`, `lwarx`, and optionally `ldarx`.

## Control Flow

`main` runs reservation tests, sign-copy tests, optional double-pair tests, `lfiwax`, and parity tests. Each helper prepares operands, executes one or more Power instructions with inline assembly, and prints the observed register or memory result.

## Dependencies

It depends on `stdio.h`, `config.h`, GNU C inline assembly, PowerPC register constraints, and `HAVE_AS_PPC_FPPO` for phased-out floating-point-pair assembler support.

## Integration Points

The file integrates with ppc32 `Makefile.am`, `.vgtest`, and stdout expectation files. It tests Valgrind/VEX decoding and emulation of Power instructions rather than Memcheck heap behavior.

## Risks

Assembler support varies by CPU flags and toolchain; the FP pair block must remain guarded. Output can differ between 32-bit and 64-bit Power handling, so ppc32 expectations should not be merged with ppc64 casually.

## Test and Build Signals

Signals are successful 32-bit PowerPC compilation and stdout lines matching expected instruction results. Build failures usually indicate missing ISA support or incorrect conditional flags.
