# Research: sources/valgrind/none/tests/s390x/cij.c

**Purpose:** This file tests signed 32-bit compare-immediate-and-branch behavior for the s390x `CIJ` opcode macro.

**Important APIs/data structures:** It defines branch print helper functions, condition mask constants, and `compare_*42` functions that compare a register value against immediate 42. `BRASLCLOBBER` lists registers clobbered by the inline branch-and-link calls.

**Control flow:** `main()` invokes equality, inequality, greater/less, less-or-equal/greater-or-equal, never, and always variants with values `-12`, `42`, and `100`. Each function binds the value to `r7`, emits `CIJ`, and prints whichever target branch executes.

**Dependencies:** It depends on `opcodes.h`, `<stdint.h>`, `<stdio.h>`, and s390x inline assembly support.

**Integration points:** This is the signed 32-bit immediate member of the compare-and-branch test family and validates Valgrind's decoding/condition evaluation for `CIJ`.

**Risks:** The test manually adjusts stack pointer register 15 before calling helper functions. Incorrect clobbers or stack adjustment could corrupt execution. Branch result is inferred from stdout, not direct assertions.

**Test/build signals:** Passing output is a stable sequence of relation labels. Any Valgrind condition-code or branch-target regression appears as stdout mismatch.
