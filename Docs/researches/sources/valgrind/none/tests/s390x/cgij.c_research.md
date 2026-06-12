# Research: sources/valgrind/none/tests/s390x/cgij.c

**Purpose:** This file tests signed 64-bit compare-immediate-and-branch behavior for the s390x `CGIJ` opcode macro.

**Important APIs/data structures:** It defines branch-target print helpers (`if_eq`, `if_ne`, `if_gt`, etc.), condition mask constants (`NEVER`, `GT`, `LT`, `NE`, `EQ`, `LE`, `GE`, `ALWAYS`), and comparison functions such as `compare_eq42`, `compare_ne42`, and `compare_always`.

**Control flow:** `main()` calls each comparison function with `-12`, `42`, and `100`. Each function binds the tested value to `r7`, emits `CGIJ(7,mask,8,2a)` against immediate 42, and uses branch targets to print which path was taken.

**Dependencies:** It includes `opcodes.h` for `CGIJ` and uses s390x inline assembly with `brasl` calls. `BRASLCLOBBER` declares condition, general, and floating registers clobbered by branch-and-link calls.

**Integration points:** This is one of a family of compare-immediate/jump tests (`cij`, `cgij`, `clij`, `clgij`) validating signed/unsigned and 32/64-bit variants.

**Risks:** Stack adjustment around inline calls must remain balanced. Condition mask constants use hexadecimal token letters such as `C`, `A`, and `E` inside opcode macros, so C expression expectations do not apply. The test detects behavior through printed branch targets only.

**Test/build signals:** Passing output shows the expected relation text for each value/mask combination. Failures include wrong branch prints, crashes from clobbered stack/registers, or assembler issues with opcode macros.
