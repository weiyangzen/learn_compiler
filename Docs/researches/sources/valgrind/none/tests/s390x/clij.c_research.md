# Research: sources/valgrind/none/tests/s390x/clij.c

**Purpose:** This file tests unsigned 32-bit compare-immediate-and-branch behavior for the s390x `CLIJ` opcode macro.

**Important APIs/data structures:** It defines branch-target helper functions, condition mask constants, and `compare_*42` functions that test a `uint32_t` input against immediate 42.

**Control flow:** `main()` calls all compare variants with `12`, `42`, and `100`. Each variant binds the value to `r7`, executes `CLIJ`, and prints the path selected by the branch condition.

**Dependencies:** It includes `opcodes.h`, stdint, and stdio, and depends on s390x inline assembly plus correct `BRASLCLOBBER` declarations.

**Integration points:** It is the unsigned 32-bit immediate counterpart to `cij.c` and feeds the expected-output based s390x branch instruction suite.

**Risks:** Only small positive values are tested, so unsigned high-bit edge cases are absent. Manual stack adjustment and inline `brasl` calls are fragile. Condition masks are encoded through macros rather than assembler mnemonics.

**Test/build signals:** Passing output contains expected relation strings and taken/not-taken labels. Failures present as stdout diffs or assembly build errors.
