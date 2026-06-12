# Research: sources/valgrind/none/tests/mips64/macro_int.h

## Purpose
This header provides reusable inline-assembly wrappers for MIPS64 integer instruction tests. It abstracts common patterns for register-register, register-immediate, unary, HI/LO, and `lui`-style instructions while printing deterministic result lines.

## Important APIs/data structures
`TEST1(instruction, RSval, RTval, RD, RS, RT)` initializes two source registers, clears the destination, executes a three-register instruction, and prints `rd`, `rs`, and `rt`. `TEST2(instruction, RSval, imm, RT, RS)` handles immediate instructions and prints the immediate. `TEST3(instruction, RSval, RD, RS)` handles unary register operations. `TEST4` and `TEST5` execute instructions that affect HI/LO, either after clearing HI/LO or initializing them from source registers. `TEST6(instruction, imm, RT)` supports immediate load-style instructions such as `lui`.

## Control flow
The header has no standalone flow. Each macro expands to a single scoped block with volatile assembly followed by `printf()`. The assembly generally moves C operands into named MIPS registers, prepares destination or HI/LO state, executes the instruction string supplied by the caller, moves architectural results back into C variables, and emits a trace line.

## Dependencies
This header does not include other files directly. It expects callers to include `stdio.h` and provide any data fixtures and loop control. It relies on MIPS64 assembler support for named registers, `move`, `mthi`, `mtlo`, `mfhi`, and `mflo`.

## Integration points
Within this work item, `logical_instructions.c` uses `TEST1`, `TEST2`, and `TEST6`. Other integer instruction tests can reuse the HI/LO macros for multiply/divide style instructions and the unary macro for move/count/bit operations.

## Risks
The macros rely on caller-supplied instruction strings matching the register operands declared in the macro arguments; inconsistencies can produce misleading output or assembler errors. Clobber lists name only the explicit registers, and there is no `memory` clobber because these wrappers are register-focused. Values are printed as `unsigned long long`, so signed-operation tests must interpret bit patterns rather than signed decimal values.

## Test/build signals
This header is tested through consumers. Good signals are clean assembly expansion, no register allocation conflicts, and stable trace lines showing correct destination, source, immediate, HI, and LO values for each invoking test.
