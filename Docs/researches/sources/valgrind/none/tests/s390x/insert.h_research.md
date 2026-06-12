# Research: sources/valgrind/none/tests/s390x/insert.h

## Purpose
`insert.h` provides reusable macro fixtures for s390x insert instruction tests.

## Important APIs/Data Structures
The important macros are `INSERT_REG_MEM`, `INSERT_REG_IMM`, `INSERT_ICY`, and sweep macros `memsweep`, `immsweep`, and `icysweep`. It also declares a volatile global `v` to work around GCC code generation issues.

## Control Flow
The insert macros set a temporary register, execute the supplied instruction or encoded macro, capture condition code with `ipm`, and print before/after values. Sweep macros invoke those wrappers over a fixed set of edge-pattern inputs.

## Dependencies
It depends on GNU C statement expressions, s390x inline assembly, `printf`, and for `INSERT_ICY` an `ICY` macro supplied by `opcodes.h` in the including translation unit.

## Integration Points
`insert.c` and `insert_EI.c` include this header to share output formatting and operand sweeps.

## Risks
Because this is a header of macros, it depends on include order and caller-provided instruction macro names. Fixed register bindings in `INSERT_ICY` can conflict if changed carelessly.

## Test/Build Signals
Build success in consumers confirms macro names and constraints are valid. Runtime signal is complete printed sweeps without assembler or register allocation failures.
