# Research: sources/valgrind/none/tests/s390x/cgrj.c

**Purpose:** This file tests signed 64-bit compare-register-and-branch behavior for the s390x `CGRJ` opcode macro.

**Important APIs/data structures:** It defines branch print helpers, `BRASLCLOBBER`, condition mask constants, and comparison functions `compare_never`, `compare_always`, `compare_le`, `compare_ge`, `compare_gt`, `compare_lt`, `compare_eq`, and `compare_ne`.

**Control flow:** `main()` calls every comparison function with `(-12,42)`, `(42,42)`, and `(100,42)`. Each function binds operands to `r7` and `r8`, emits `CGRJ(7,8,8,mask)`, and prints the target function reached.

**Dependencies:** It includes `opcodes.h` for `CGRJ`, fixed-width integer types, and s390x inline assembly with `brasl` calls and explicit stack adjustment.

**Integration points:** It complements `cgij.c` by testing register second operands instead of immediate 42 and belongs to the broader branch-condition family in the s390x testsuite.

**Risks:** The inline assembly calls C functions from inside an asm block, so clobber coverage and stack adjustment are critical. Condition mask tokens are macro operands, not normal numeric comparisons. Any change in printed labels affects expected output.

**Test/build signals:** Passing execution prints the expected signed comparison relation or taken/not-taken outcome for all masks. Failures show as wrong label output, bad stack behavior, or opcode macro build errors.
