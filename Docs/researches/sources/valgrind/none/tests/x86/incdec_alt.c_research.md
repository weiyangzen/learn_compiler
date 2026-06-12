# Research: sources/valgrind/none/tests/x86/incdec_alt.c

## Purpose
This regression test checks redundant `inc` and `dec` encodings for word and long operands. It ensures the alternate `FF /0` and `FF /1` forms behave like canonical inc/dec instructions and update flags correctly.

## Important APIs/Data Structures
Globals `a1` and `a2` are inputs, while `r1` through `r8` capture register and EFLAGS snapshots. The assembly function `foo` performs all tested operations and stores results into those globals.

## Control Flow
`main` initializes `a1`, `a2`, and result globals, calls `foo`, then prints each captured value. `foo` clears EFLAGS, loads `a1` into `eax` and `a2` into `edx`, emits raw bytes for `inc %eax`, `inc %dx`, `dec %edx`, and `dec %ax`, and captures register plus flags after each operation.

## Dependencies
The file includes `tests/asm.h` for `VG_SYM` and `<stdio.h>` for output. It depends on top-level GNU assembly, raw instruction bytes, 32-bit x86 registers, and `pushfl`/`popl` for EFLAGS capture.

## Integration Points
This source integrates with Valgrind's decoder and arithmetic-flag semantics for alternate inc/dec encodings. It is standalone and exposes the full result through deterministic stdout.

## Risks
The test is fixed to 32-bit x86. Inc/dec flag behavior is subtle because carry is not modified, so clearing EFLAGS before the sequence is part of the expected contract. Raw byte encodings make readability lower but preserve exact decoder coverage.

## Test/Build Signals
Successful execution prints eight deterministic hexadecimal lines. Register mismatches indicate wrong operand-size or alternate-encoding execution; flag mismatches indicate incorrect inc/dec EFLAGS modeling.
