# Research: sources/valgrind/none/tests/s390x/cdsg.c

**Purpose:** This file tests the s390x `cdsg` compare-double-and-swap-grand instruction on aligned quad-word operands.

**Important APIs/data structures:** `quad_word` is a 16-byte-aligned high/low 64-bit pair. Global `_op1`, `_op2`, and `_op3` provide aligned storage for the instruction. `test()` initializes operands, executes `cdsg`, prints state, and verifies condition code plus side effects.

**Control flow:** `main()` runs one equal case and two unequal cases differing in only high or low parts. `test()` loads register pairs with `lmg`, executes `cdsg`, stores updated register pairs, extracts condition code, and checks which operands changed.

**Dependencies:** It depends on s390x inline assembly and quad-word alignment. The source uses fixed registers `r0`-`r3`, `lmg`, `stmg`, and `cdsg`.

**Integration points:** This is the 128-bit compare-and-swap counterpart to `cds.c`, covering Valgrind's atomic instruction semantics for s390x.

**Risks:** Alignment is mandatory; moving operands from globals to stack storage without preserving alignment would break the test. Operand naming is subtle: comments describe instruction operands in architecture order, while C variables model before/after state.

**Test/build signals:** Passing output contains correct before/after states and `cc` values without diagnostic messages. Failures are operand preservation/update messages, alignment-related runtime faults, or expected-output diffs.
