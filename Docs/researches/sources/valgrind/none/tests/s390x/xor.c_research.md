# Research: sources/valgrind/none/tests/s390x/xor.c

## Purpose
Runs the main XOR instruction matrix for s390x register, memory, immediate byte, and long-displacement forms.

## Important APIs/Data Structures
`do_regmem_insns()` sweeps `x`, `xg`, `xr`, `xgr`, and `xy` through shared `xor.h` macros. `do_imm_insns()` sweeps memory-immediate `xi` and long-displacement immediate `xiy` constants.

## Control Flow
`main()` calls `do_regmem_insns()` for many edge/pattern right-hand operands, then runs the immediate tests.

## Dependencies
Depends on `<stdio.h>`, `xor.h`, and `opcodes.h`. Requires normal XOR mnemonics plus opcode macros for `XY` and `XIY` forms.

## Integration Points
Primary XOR regression for Valgrind's s390x logical instruction decoding, result values, and CC behavior.

## Risks
The output matrix is large and generated through macros, so expected-output maintenance must be careful. Some right-hand constants are intentionally duplicated or similar to cover high/low halves.

## Test/Build Signals
Passing output is deterministic XOR result/CC lines. Failures isolate to a printed instruction form and operands.
