# Research: sources/valgrind/none/tests/s390x/xor.h

## Purpose
Provides reusable macros for s390x XOR instruction tests, covering register-memory, register-register, register-immediate, memory-immediate, long-displacement `xy`, and long-displacement immediate `xiy` forms.

## Important APIs/Data Structures
Macros `XOR_REG_MEM`, `XOR_REG_REG`, `XOR_REG_IMM`, `XOR_MEM_IMM`, `XOR_XY`, and `XOR_XIY` execute an instruction, extract CC, and print operands/result. Sweep macros iterate fixed edge and bit-pattern values.

## Control Flow
The header has no entry point. Consumer files define which instruction forms and constants to sweep, then use these macros to generate deterministic output.

## Dependencies
Depends on `<stdio.h>`, GNU inline assembly, s390x constraints, and opcode macros from `opcodes.h` for immediate/raw forms. It also defines global volatile `v` as a code-generation workaround.

## Integration Points
Shared by `xor.c` and `xor_EI.c` to keep XOR result and CC reporting consistent across instruction forms.

## Risks
As a header with global storage and many statement-expression macros, it is intended for single-translation-unit tests. Token-pasted immediates have strict formatting requirements. Long-displacement forms bind specific registers.

## Test/Build Signals
Build/test signals come from consumers; passing output is a stable XOR matrix with `(cc=N)` fields.
