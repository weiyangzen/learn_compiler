# Research: sources/nasm/travis/test/andbyte.asm

## Purpose
16-bit byte-immediate arithmetic regression for stack pointer operations with explicit and implicit byte immediates.

## Important APIs/Data Structures
Uses BITS 16 and add/adc/and/sbb/sub sp with byte -0x10 and plain -0x10 forms.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
Immediate-size optimization must preserve equivalent encodings where intended.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
