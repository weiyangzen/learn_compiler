# Research: sources/valgrind/none/tests/s390x/clgrj.c

**Purpose:** This file tests unsigned 64-bit compare-register-and-branch behavior for the s390x `CLGRJ` opcode macro.

**Important APIs/data structures:** It defines branch print helpers, mask constants, and comparison functions for never, always, equality, inequality, and ordered relations between two `uint64_t` values.

**Control flow:** `main()` compares `12`, `42`, and `100` against register value `42` through every condition function. The inline assembly binds values to `r7`/`r8`, emits `CLGRJ`, and calls print helpers depending on the branch result.

**Dependencies:** It includes `opcodes.h`, fixed-width types, stdio, and uses s390x inline assembly with `brasl` and explicit clobber lists.

**Integration points:** It complements `clrj.c` for unsigned 32-bit register compares and `cgrj.c` for signed 64-bit compares.

**Risks:** Like `clgij.c`, the chosen values do not cover high-bit unsigned ordering. The asm block calls C functions, making stack and clobber correctness important. Output labels are the only assertion mechanism.

**Test/build signals:** Passing output is the expected set of relation labels. Regressions appear as stdout diffs or runtime instability in branch/call handling.
