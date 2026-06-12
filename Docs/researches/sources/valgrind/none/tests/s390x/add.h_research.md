# Research: sources/valgrind/none/tests/s390x/add.h

**Purpose:** This header is the shared harness for s390x add instruction tests. It abstracts instruction execution across register-memory, register-register, immediate, memory-immediate, long-displacement, and extended-immediate encodings while printing normalized result and condition-code traces.

**Important APIs/data structures:** The key macros are `ADD_REG_MEM`, `ADD_REG_REG`, `ADD_REG_IMM`, `ADD_MEM_IMM`, `ADD_REG_LDISP`, `ADD_REG_XIMM`, and sweep macros `memsweep`, `regsweep`, `immsweep`, `memimmsweep`, `ahysweep`, `ldispsweep`, `ximmsweep`, and `for_each_m2`. It declares a global `volatile long v` as a workaround for GCC code-generation issues.

**Control flow:** Consumer tests define instruction-emitting macros and call sweeps. Each execution macro initializes operands, optionally seeds the carry flag by manipulating register 0, executes the supplied instruction, extracts the condition code with `ipm`/`srl`, stores any workaround result in `v`, and prints a formatted line.

**Dependencies:** The header includes `<stdio.h>` and expects consumers to provide instruction macros, often from `opcodes.h`. It relies on s390x GCC inline assembly constraints such as `d`, `Q`, fixed register bindings, and condition-code clobbers.

**Integration points:** It is shared by `add.c`, `add_EI.c`, `add_GE.c`, and `add-z14.c`, establishing their common output format and operand sweep sets.

**Risks:** Macro token-pasting for immediates and opcodes is fragile. Fixed-register assumptions, especially registers 2 and 5 in some forms, can conflict with compiler behavior if constraints change. The global `v` workaround is part of correctness for some codegen paths.

**Test/build signals:** Consumers should build on s390x and produce stable add trace lines with `cc=` values. Changes should be checked against all add-family expected outputs because one macro edit has broad test impact.
