# Research: sources/nasm/travis/test/aouttest.asm

## Purpose
Classic a.out backend regression for global/data/BSS/common symbols, local labels, external call relocation, and cross-section references.

## Important APIs/Data Structures
Uses BITS 32, GLOBAL/EXTERN/COMMON, .text/.data/.bss sections, local label .label, calls to _printf, data pointers to text/self/BSS symbols, and resd reservations.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
a.out relocation records and symbol visibility are the primary backend risk.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
