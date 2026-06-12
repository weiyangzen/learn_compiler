# Research: sources/valgrind/none/tests/s390x/sub_EI.c

## Purpose
Tests extended-immediate logical subtraction forms `SLFI` and `SLGFI` over a matrix of immediate constants and left-hand operands.

## Important APIs/Data Structures
`do_imm_insns()` calls `immsweep()` from `sub.h` for 32-bit and 64-bit logical subtract-immediate encodings supplied by `opcodes.h`.

## Control Flow
`main()` simply runs `do_imm_insns()` and returns. Each sweep prints result and CC for all left-hand edge operands.

## Dependencies
Depends on `<stdio.h>`, `sub.h`, and `opcodes.h`. Requires opcode macros `SLFI` and `SLGFI` and s390x inline assembly.

## Integration Points
Complements `sub.c` by covering immediate encodings that are not ordinary mnemonic string forms.

## Risks
The immediate constants are token-pasted into output and asm, so formatting must remain exact. The test depends on `sub.h` CC setup and volatile workaround behavior.

## Test/Build Signals
Passing output is deterministic immediate subtraction lines for each constant. Build failures indicate missing opcode macros or unsupported instruction encoding.
