# Research: sources/nasm/travis/test/aoutso.asm

## Purpose
NetBSD/FreeBSD a.out shared-library backend regression for globals, locals, COMMON, GOT/PLT relocations, and text/data/BSS references.

## Important APIs/Data Structures
Uses BITS 32, EXTERN/GLOBAL/COMMON, function/data symbol annotations, sections .text/.data/.bss, NASM local labels, wrt ..gotpc/..got/..gotoff/..plt/..sym relocations, and calls to _printf.

## Control Flow
Assembly proceeds top to bottom through directives and macro expansion, then NASM emits bytes or diagnostics according to the command-line format used by the surrounding test harness.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated by its paired JSON descriptor under sources/nasm/travis/test, which selects format/options and expected output files.

## Risks
a.out relocation flavor handling, GOT base calculation, and symbol type/size annotations are backend-sensitive.

## Test/Build Signals
Build signal is determined by the paired JSON descriptor and nasm-t.py comparison.
