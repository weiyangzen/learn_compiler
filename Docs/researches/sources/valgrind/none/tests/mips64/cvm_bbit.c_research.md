# Research: sources/valgrind/none/tests/mips64/cvm_bbit.c

## Purpose
This file tests Cavium OCTEON bit-branch instructions. It verifies that `bbit0`, `bbit1`, `bbit032`, and `bbit132` branch on the expected low and high word bit positions.

## Important APIs/Data Structures
There are no exported APIs or custom data structures. `main()` contains four inline-assembly loops. The first two use `int` outputs for `bbit0` and `bbit1` on bit 3 of a 32-bit value. The second pair use `long long int` values and step by `0x100000000` to test the 32-bit-offset branch forms `bbit032` and `bbit132`.

## Control Flow
The body is compiled only when `_MIPS_ARCH_OCTEON` is defined. For `bbit0`, the assembly increments `$t0` until bit 3 becomes set. For `bbit1`, it decrements from `0xff` until bit 3 clears. The high-word forms do the same idea using 64-bit increments and decrements. C then prints `PASS` or `FAIL` based on exact terminal values.

## Dependencies
The file includes `<stdio.h>` and depends on the assembler supporting OCTEON branch-bit mnemonics, `.set noreorder`, and MIPS register names. It also depends on 64-bit arithmetic instructions for the high-word tests.

## Integration Points
This test plugs into Valgrind's MIPS/OCTEON branch decoder coverage. It directly exercises branch target handling, no-delay-slot reordering constraints, and bit-number interpretation for both normal and `32` suffixed forms.

## Risks
The labels are local to separate inline assembly statements; label name collisions are avoided by using distinct names. Missing `cc` or `memory` clobbers are acceptable because the snippets only communicate through explicit register outputs, but compiler handling of fixed `$t0`/`$t1` clobbers still matters. On non-OCTEON builds the test returns without coverage.

## Test/Build Signals
Build success requires an OCTEON-capable target assembler. Runtime success is four lines reporting `TEST bbit0: PASS`, `TEST bbit1: PASS`, `TEST bbit032: PASS`, and `TEST bbit132: PASS`.
