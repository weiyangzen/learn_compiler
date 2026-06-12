# Research: sources/nasm/travis/test/amx-2.asm

## Purpose
SRC/BIN dual-form AMX encoding fixture for a specific TDPFP16PS VEX form.

## Important APIs/Data Structures
Defines testcase macro that emits raw db bytes under BIN or source instruction under SRC, then assembles BITS 64 testcase for {vex} TDPFP16PS tmm2,tmm1,tmm0.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
The file intentionally compares hand-coded bytes with assembler output; either side changing independently breaks the pair.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
