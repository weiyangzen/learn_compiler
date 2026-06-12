# Research: sources/nasm/travis/test/absolute.asm

## Purpose
Absolute section regression that reserves data at an absolute location derived from a code label.

## Important APIs/Data Structures
Uses optional org macro check, labels init_foo/init_bar, absolute init_bar+7, resb/resd, and references b1/b2 from code.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
ABSOLUTE changes location-counter semantics; incorrect handling corrupts b1/b2 offsets.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
