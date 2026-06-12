# Research: sources/nasm/travis/test/alonesym-obj.asm

## Purpose
OBJ backend regression for many global symbols defined after a large reservation in a public use32 segment.

## Important APIs/Data Structures
Uses section DOS32DATA align=16 public use32 FLAT class=..., dozens of global symNNNN declarations, resb 20000h, and resd symbol definitions.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
OBJ symbol table indexing/record sizing can fail when many globals follow large uninitialized data.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
