# Research: sources/nasm/travis/test/align13s.asm

## Purpose
Expected-error fixture for non-power-of-two ALIGN when smartalign is enabled.

## Important APIs/Data Structures
Uses %use smartalign, BITS 32, INC EAX, and repeated align 13 directives.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
smartalign macro package must propagate or diagnose invalid alignment consistently.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
