# Research: sources/valgrind/none/tests/mips32/branch_pc.c

## Purpose
This file tests MIPS R6 floating-point compact branch instructions and their program-counter effects. It is active only when `__mips_isa_rev >= 6`.

## Important APIs/Data Structures
- `u_double` overlays a `double` with an array of 64-bit bit patterns for FPU condition inputs.
- `condition` and `a[]` provide floating-point and raw-bit operands.
- `TEST` is the main macro harness for `bc1eqz` and `bc1nez`, combining FPU loads, branch targets, link-style flow, and a result accumulator.

## Control Flow
`main` prints `bc1eqz` and `bc1nez` sections, then invokes `TEST` across multiple FPU register pairs and operand offsets. The macro initializes FPU registers, executes the target branch, accumulates distinct constants along possible paths, and prints the resulting path code.

## Dependencies
The file depends on `<stdio.h>`, GCC inline assembly, MIPS R6 FPU branch mnemonics, `l.d`, `bal`, and FPU register naming. The active body depends on `__mips_isa_rev >= 6`.

## Integration Points
`Makefile.am` builds `branch_pc` and distributes `branch_pc.vgtest` plus `branch_pc.stdout.exp`. It complements broader branch tests by focusing on floating-point compact branch target and PC behavior.

## Risks
The `condition` initializer has fewer explicit array elements than some indexed macro calls imply, relying on aggregate storage layout and zero initialization. PC-path scoring is encoded as magic constants, so expected-output files are the practical specification. R6-only assembly will not build on older assemblers if guards or flags are wrong.

## Test/Build Signals
Passing output is an exact list of `bc1eqz:: result:` and `bc1nez:: result:` lines matching the fixture. Mismatches point at branch condition evaluation, target calculation, delay-slot assumptions, or FPU register value handling.
