# Research: sources/valgrind/none/tests/arm64/crc32.c

## Purpose
This ARM64 instruction test exercises the AArch64 CRC32 and CRC32C instructions in byte, halfword, word, and doubleword forms. It verifies that Valgrind decodes and emulates the CRC extension instructions while preserving the expected destination register and NZCV flag behavior.

## Important APIs/Data Structures
- Local typedefs define fixed-width-style aliases such as `UInt`, `ULong`, and `Bool`.
- `TESTINST3(instruction, RMval, RNval, RD, RM, RN, carryin)` is the central inline-assembly macro. It seeds NZCV, loads two operand registers, executes one textual instruction, reads the destination and NZCV back, and prints a normalized trace line.
- `main(void)` invokes `TESTINST3` for `crc32b`, `crc32h`, `crc32w`, `crc32x`, and the corresponding Castagnoli `crc32c*` forms.

## Control Flow
The program prints a `CRC32/CRC32C` header and then runs a fixed table of operand pairs through each CRC instruction variant. Every macro expansion performs register setup, instruction execution, result capture, flag capture, and formatted output before the next case runs.

## Dependencies
- Standard headers: `<stdio.h>`, `<malloc.h>`, `<string.h>`, and `<assert.h>`, though only stdio is materially used by the visible test body.
- GCC/Clang AArch64 inline assembly support.
- Hardware and assembler support for `-march=armv8-a+crc` or a superset such as `-march=armv8-a+crc+crypto`, as noted in the file comment.

## Integration Points
This file is part of Valgrind's ARM64 `none` test suite. It targets Valgrind's instruction decoder and IR lowering for CRC opcodes, with stdout acting as the golden comparison stream. The macro's NZCV handling also connects the test to flag-state preservation in the translated CPU model.

## Risks
- The source is architecture-specific and will not compile for non-AArch64 targets or without the CRC extension enabled.
- Inline assembly names fixed registers via macro stringification, so edits must keep operand register widths consistent with the tested instruction.
- CRC instructions should not meaningfully alter NZCV, making the flag output sensitive to any Valgrind or assembler misunderstanding of side effects.

## Test/Build Signals
The build signal is successful AArch64 compilation with CRC instructions accepted by the assembler. Runtime success is a stable sequence of `rd`, `rm`, `rn`, carry-in, and NZCV trace lines that match native hardware output when run directly and through Valgrind.
