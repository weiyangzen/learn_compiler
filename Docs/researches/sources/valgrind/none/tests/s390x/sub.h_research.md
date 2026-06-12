# Research: sources/valgrind/none/tests/s390x/sub.h

## Purpose
Provides reusable macros for s390x subtraction instruction tests, covering register-memory, register-register, immediate, long-displacement, borrow/no-borrow setup, and operand sweeps over edge values.

## Important APIs/Data Structures
Key macros include `SUB_REG_MEM`, `SUB_REG_REG`, `SUB_REG_IMM`, and `SUB_REG_LDISP`, each executing an instruction, extracting CC with `ipm`, and printing operands/result. Sweep macros run a fixed set of boundary values; `for_each_m2` supplies right-hand operands.

## Control Flow
The header has no `main()`. Including C files define instruction spelling macros, call sweep macros, and rely on this header to print the operation matrix.

## Dependencies
Depends on `<stdio.h>`, inline s390x assembly, a global volatile `v` workaround variable, and, for some users, opcode macros supplied by `opcodes.h`.

## Integration Points
Shared by `sub.c`, `sub-z14.c`, and `sub_EI.c` to keep subtraction test generation consistent across instruction forms.

## Risks
The header defines a global `volatile long v`, so it should be included in only one translation unit per program. Immediate macros stringify/token-paste constants, making call syntax strict. CC setup via register 0 is part of the test and must not be optimized away.

## Test/Build Signals
Build signals come from consumers. Passing consumers print stable subtraction result/CC lines over all edge operands.
