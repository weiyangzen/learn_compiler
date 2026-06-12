# Research: sources/valgrind/none/tests/s390x/clrj.c

**Purpose:** This file tests unsigned 32-bit compare-register-and-branch behavior for the s390x `CLRJ` opcode macro.

**Important APIs/data structures:** It defines branch print helpers, condition masks, and comparison functions accepting two `uint32_t` values for all tested conditions.

**Control flow:** `main()` compares `12`, `42`, and `100` against register value `42` through equality, inequality, ordered, never, and always branch conditions. Each comparison function binds values to `r7` and `r8`, emits `CLRJ`, and prints the reached branch target.

**Dependencies:** It includes `opcodes.h`, stdint, stdio, and relies on s390x inline assembly with branch-and-link helper calls.

**Integration points:** This is part of the register-compare branch family with `cgrj.c`, `clgrj.c`, and related immediate tests.

**Risks:** Coverage is limited to low unsigned values. The inline assembly executes C helper calls from within asm, so clobber completeness and stack restoration are important. Expected-output comparison is the only assertion.

**Test/build signals:** Passing output has stable branch labels. Failures show as relation label mismatches, crashes, or assembler macro issues.
