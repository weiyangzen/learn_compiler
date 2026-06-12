# Research: sources/valgrind/none/tests/s390x/comp-2.c

## Purpose
This file is the unsigned companion to `comp-1.c`. It validates s390x unsigned compare instructions `clr`, `clgr`, `clgfr`, `cl`, `clg`, `clgf`, `clfi`, and `clgfi` by printing the condition code produced for representative unsigned operand pairs.

## Important APIs/Data Structures
The core macros are named `SCOMP_REG_REG`, `SCOMP_REG_MEM`, and `SCOMP_REG_IMM`, although they operate on `uint64_t` values in this file. The `run_scomp_*` macros expand unsigned test vectors over zero, small magnitudes, and high signed-boundary constants interpreted as unsigned. `RIL_RU` is redefined to emit unsigned immediate instruction forms from `opcodes.h`.

## Control Flow
`main()` calls the three grouped comparison drivers. Each driver invokes macro-generated inline assembly, extracts the condition code with `ipm` and `srl`, and prints the instruction name, operands, and `cc`.

## Dependencies
The file depends on standard integer/format headers and `opcodes.h`. It must be compiled for s390x because it names s390x mnemonics and uses s390x register constraints.

## Integration Points
The deterministic stdout stream is consumed by Valgrind's s390x tests to compare native unsigned comparison semantics with VEX translation behavior.

## Risks
The function names still say `signed_comparison_*`, which is misleading but not behavioral. Boundary constants like `INT64_MIN` are intentionally reinterpreted as `uint64_t`; changing types or printf formats would alter expected output. Register-immediate paths pin operand one to register 8.

## Test/Build Signals
Build success indicates assembler support for all tested unsigned compare forms. Runtime success is a complete list of stable `cc` values without crashes or unexpected formatting drift.
