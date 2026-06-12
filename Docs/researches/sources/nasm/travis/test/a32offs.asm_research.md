# Research: sources/nasm/travis/test/a32offs.asm

## Purpose
16/32-bit LOOP address-size prefix regression for a32 and a16 loop operands.

## Important APIs/Data Structures
Uses BITS 16/32, labels foo/bar/baz/qux, a32 loop, a16 loop, and explicit ECX/CX loop operands.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
Loop address-size defaults and explicit counter-register operands are mode-sensitive.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
