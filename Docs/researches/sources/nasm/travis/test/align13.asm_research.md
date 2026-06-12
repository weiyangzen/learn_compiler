# Research: sources/nasm/travis/test/align13.asm

## Purpose
Expected-error fixture for non-power-of-two ALIGN in normal alignment mode.

## Important APIs/Data Structures
Uses BITS 32, INC EAX anchors, repeated align 13 directives, and an align 13 that should be a no-op at an already aligned location.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
ALIGN validation must reject non-power-of-two values consistently across optimization levels.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
