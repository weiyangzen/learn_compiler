# Research: sources/nasm/travis/test/addr64x.asm

## Purpose
64-bit addressing/displacement-size regression around RSP-based memory operands and byte displacements.

## Important APIs/Data Structures
Uses BITS 64, MOV with [rax], [rsp +/- constants], explicit byte displacement, RSI stores, and character immediates.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
Displacement shortening, SIB emission for RSP, and warning text for byte-forced out-of-range values are the main risks.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
