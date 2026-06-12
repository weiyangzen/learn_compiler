# Research: sources/newlib-cygwin/newlib/libc/machine/h8500/Makefile.inc

## Purpose
Adds H8/500 arithmetic helper, pointer-size helper, and setjmp sources to libc.

## Important APIs/Data Structures
Extends `libc_a_SOURCES` with `divsi3.c`, `mulsi3.c`, `divhi3.S`, `shifts.c`, `cmpsi.c`, `psi.S`, and `setjmp.S`.

## Control Flow
No runtime flow; build metadata only.

## Dependencies
Depends on newlib make expansion and H8/500 compiler/assembler support.

## Integration Points
Integrates compiler runtime helpers and nonlocal jumps needed by H8/500 libc.

## Risks
Omitted helpers could break compiler-generated arithmetic operations. Duplicate helpers, such as `__mulhi3` also present in `mulhi3.c`, need build-system awareness.

## Test/Build Signals
H8/500 builds should compile the listed files and resolve compiler helper symbols.
