# Research: sources/valgrind/none/tests/s390x/or.h

## Purpose
`or.h` provides reusable macro fixtures for testing s390x OR instructions.

## Important APIs/Data Structures
Key macros include `OR_REG_MEM`, `OR_REG_REG`, `OR_REG_IMM`, `OR_MEM_IMM`, `memsweep`, `regsweep`, `immsweep`, `memimmsweep`, `OR_OY`, `OR_OIY`, `oysweep`, and `oiysweep`.

## Control Flow
The macros set up temporary register or memory operands, execute the supplied instruction, capture condition code where relevant, and print formatted results. Sweep macros repeat over fixed edge-pattern inputs.

## Dependencies
It uses GNU C statement expressions, `printf`, s390x inline assembly constraints, and encoded `OY`/`OIY` macros supplied by `opcodes.h` in consumers.

## Integration Points
`or.c` and `or_EI.c` share this header for consistent logical-OR test output.

## Risks
As a macro header, it is sensitive to caller scope and instruction macro naming. Memory-immediate tests mutate local storage and must print the updated value after the instruction.

## Test/Build Signals
Consumer builds validate instruction macros and constraints. Runtime signal is full deterministic output without assembler/register allocation failures.
