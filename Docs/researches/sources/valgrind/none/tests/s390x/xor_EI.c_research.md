# Research: sources/valgrind/none/tests/s390x/xor_EI.c

## Purpose
Tests extended-immediate XOR forms `XIHF` and `XILF`, which XOR high or low 32-bit immediate fields into a 64-bit register.

## Important APIs/Data Structures
`do_imm_insns()` calls `immsweep()` from `xor.h` for many immediate bit patterns, including byte, halfword, high-half, all-ones, alternating, and zero constants.

## Control Flow
`main()` runs the immediate sweep and returns. Each expansion prints the original operand, immediate, result, and CC.

## Dependencies
Depends on `<stdio.h>`, `xor.h`, and `opcodes.h` for `XIHF` and `XILF` opcode macros.

## Integration Points
Complements `xor.c` by covering EI-format instructions that use opcode macros rather than plain assembler mnemonics.

## Risks
Immediate token formatting is strict, and the expected output depends on whether the immediate affects the high or low half. Header-defined global `v` and register binding assumptions apply.

## Test/Build Signals
Passing output is a deterministic set of `XIHF`/`XILF` result lines. Build failures indicate missing EI opcode support.
