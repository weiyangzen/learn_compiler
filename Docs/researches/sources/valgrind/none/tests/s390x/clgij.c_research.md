# Research: sources/valgrind/none/tests/s390x/clgij.c

**Purpose:** This file tests unsigned 64-bit compare-immediate-and-branch behavior for the s390x `CLGIJ` opcode macro.

**Important APIs/data structures:** It defines branch print helpers, condition mask constants, and functions comparing a `uint64_t` value against immediate 42 for all condition masks.

**Control flow:** `main()` runs each comparison function with values `12`, `42`, and `100`. Each function binds its value to `r7`, emits `CLGIJ(7,mask,8,2a)`, and prints the branch target reached.

**Dependencies:** It includes `opcodes.h`, stdint, stdio, and uses s390x inline assembly with explicit stack adjustment and `brasl`.

**Integration points:** It is the unsigned 64-bit immediate member of the compare/jump test family, paired with `cgij.c` for signed semantics.

**Risks:** The current test values are all non-negative small values, so unsigned-vs-signed differences are not stressed at high-bit boundaries. Condition mask constants are macro tokens. Stack/clobber correctness is required for inline calls.

**Test/build signals:** Passing output prints expected branch labels for all masks. Failures are visible as stdout relation mismatches or asm/opcode macro errors.
