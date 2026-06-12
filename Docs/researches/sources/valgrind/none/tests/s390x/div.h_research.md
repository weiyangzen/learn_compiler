# Research: sources/valgrind/none/tests/s390x/div.h

## Purpose
`div.h` provides macro fixtures for testing s390x divide instructions with register-memory and register-register operands.

## Important APIs/Data Structures
The key macros are `DIV_REG_MEM`, `DIV_REG_REG`, `memsweep`, and `regsweep`. They model the paired dividend registers, execute a named instruction, copy registers back, and print quotient/remainder results.

## Control Flow
Each instruction macro loads temporary dividend halves into registers 2 and 3, executes the supplied instruction with either a memory (`Q`) or register (`d`) divisor, stores updated registers back, and prints a result line. Sweep macros repeat this over representative dividend values.

## Dependencies
It uses GCC statement expressions, extended inline assembly, `printf`, and s390x register constraints.

## Integration Points
`div.c` supplies the instruction names and divisor values. The macros centralize output formatting so multiple divide opcodes produce comparable test lines.

## Risks
The macros force clobbers for registers 2 and 3 and assume GNU C. They are not portable beyond s390x and can trigger hardware exceptions if caller-provided operands are outside safe divide ranges.

## Test/Build Signals
Build success confirms assembler support for the named divide mnemonics. Runtime signal is a full deterministic print sweep without divide traps or mismatched expected output.
