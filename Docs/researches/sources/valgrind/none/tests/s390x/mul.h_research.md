# Research: sources/valgrind/none/tests/s390x/mul.h

## Purpose
`mul.h` provides the reusable macro framework for s390x multiply instruction tests.

## Important APIs/Data Structures
It defines `union reg_pair` with two `unsigned long` halves and an `unsigned __int128` pair. Key macros are `MUL_REG_OP`, `MUL_REG_REG_REG`, `MUL_REG_XIMM`, `sweep`, `singlesweep`, `regregsweep`, `ximmsweep`, `regsweep`, `memsweep`, `rmemsweep`, `immsweep`, and `for_each_m2`.

## Control Flow
Instruction macros clear condition-code storage, execute a supplied instruction string macro, capture condition code with `ipm`, and print high/low product halves. Sweep macros apply this to fixed multiplicand patterns and `for_each_m2` supplies representative multipliers.

## Dependencies
It uses GNU C statement expressions, `unsigned __int128`, s390x inline assembly constraints, and standard I/O.

## Integration Points
`mul.c`, `mul_GE.c`, and `mul-z14.c` all use this header to keep multiply test output consistent.

## Risks
The union layout and register constraint behavior are architecture/compiler sensitive. Macro parameters are stringified/token-pasted, so callers must pass instruction macros with exactly the expected signature.

## Test/Build Signals
Consumer build success validates macro compatibility. Runtime signal is complete multiply sweep output including condition codes.
