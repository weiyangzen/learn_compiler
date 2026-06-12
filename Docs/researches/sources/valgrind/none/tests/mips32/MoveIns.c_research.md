# Research: sources/valgrind/none/tests/mips32/MoveIns.c

## Purpose
This file tests MIPS floating-point and conditional move instructions under Valgrind. It is active only for hard-float builds and otherwise compiles to an empty `main`.

## Important APIs/Data Structures
- `fs_f[]` supplies single-precision float operands across zero, positive, negative, small, and large values.
- `data[]` supplies 64-bit patterns for double/high-half floating-point register tests.
- `mem[]` supplies 32-bit bit patterns used for `mfc1`, `mtc1`, and conditional-move tests.
- Macro harnesses cover `mfc1`, `mtc1`, `mfhc1`, `mthc1`, `mov.s`, `mov.d`, `movf`, `movt`, `movn`, and `movz` variants.

## Control Flow
For hard-float builds, `main` prints a section heading and expands macros for each instruction family. Each macro loads operands into general or floating-point registers, executes the target instruction, reads the result back into C storage, and prints an exact trace line. ISA revision gates include `mfhc1`/`mthc1` for MIPS ISA rev 2 or later and exclude pre-R6 conditional move families from R6 builds.

## Dependencies
The file depends on `<stdint.h>`, `<stdio.h>`, GCC inline assembly, MIPS hard-float ABI support, FPU register naming, and assembler support for `.set oddspreg`. Double/high-half tests depend on MIPS ISA revision features.

## Integration Points
`Makefile.am` builds `MoveIns` and distributes `MoveIns.vgtest` with multiple expected stdout variants for endianness and ISA revision. The test contributes coverage for Valgrind's MIPS FPU register transfer and conditional move translation.

## Risks
The output is sensitive to floating-point formatting, endian layout, and odd/even FPU register mode. Some macro names are broad and the `MOVN.D`/`MOVZ.D` sections invoke the single-precision helper macro, so maintainers should check intent before refactoring. Soft-float builds silently skip all substantive coverage.

## Test/Build Signals
Passing signals are successful hard-float compilation and exact stdout matches for the selected architecture fixture, such as `MoveIns.stdout.exp-*`. Mismatches typically indicate FPU register pairing, high-word transfer, condition-code, or endian handling regressions.
