# Research: sources/valgrind/none/tests/s390x/sub-z14.c

## Purpose
Adds z14-specific subtraction coverage for the `sgh` instruction encoded with `.insn rxy`. It focuses on subtracting halfword memory operands into 64-bit registers.

## Important APIs/Data Structures
Defines `sgh(x,y)` as raw opcode `.insn rxy,0xe30000000039` and uses `memsweep` from `sub.h` in `do_regmem_insns()`.

## Control Flow
`main()` runs `for_each_m2(do_regmem_insns)`, testing every right-hand edge operand from the shared sweep against all left-hand values.

## Dependencies
Depends on `sub.h` for sweep and printing logic. Requires assembler support for the z14 raw instruction encoding.

## Integration Points
Extends the shared subtraction test family to a newer architecture instruction without duplicating sweep code.

## Risks
Requires z14-capable execution semantics; on older machines or emulators without support, it may not run. Raw opcode maintenance is more fragile than mnemonic use.

## Test/Build Signals
Passing output is the usual subtraction matrix for `sgh`. Failures indicate decode, sign-extension, memory operand, or CC issues.
