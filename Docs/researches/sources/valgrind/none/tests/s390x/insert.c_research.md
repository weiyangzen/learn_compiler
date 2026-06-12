# Research: sources/valgrind/none/tests/s390x/insert.c

## Purpose
`insert.c` tests insert-immediate and insert-character instructions across representative register values and memory values.

## Important APIs/Data Structures
It defines local encoding macros for `iihh`, `iihl`, `iilh`, and `iill`, then uses sweep macros from `insert.h`: `immsweep`, `memsweep`, and `icysweep`.

## Control Flow
`main` runs memory-form tests for `ic` and `icy` over many source values, then runs immediate-form tests over several 16-bit immediate patterns.

## Dependencies
It includes `insert.h` for execution/printing wrappers and `opcodes.h` for the `ICY` encoded form.

## Integration Points
This is part of the s390x none-tool instruction sweep family, sharing macro conventions with OR and multiply tests.

## Risks
The four immediate macros use raw `.long` encodings, so encoding mistakes are hard to spot. The header uses a volatile workaround variable for compiler code-generation issues.

## Test/Build Signals
Successful runs print deterministic lines showing source register, inserted value, and final register contents for each instruction.
