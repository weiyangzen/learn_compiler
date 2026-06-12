# Research: sources/valgrind/none/tests/s390x/cds.c

**Purpose:** This file tests the s390x `cds` compare-double-and-swap instruction, including successful replacement, failed comparison update, operand preservation, and condition-code results.

**Important APIs/data structures:** `quad_word` stores high/low 64-bit values used to model the register pair for operands. `test()` accepts initial operands and expected condition code, executes `cds`, prints before/after state, and validates expected side effects.

**Control flow:** `main()` creates one matching case where operand 3 is stored into operand 2 and one non-matching case where operand 2 is copied into operand 1. Each calls `test()`, which loads/stores register pairs around inline `cds` and validates field-level updates.

**Dependencies:** It includes fixed-width integer and stdio headers and relies on s390x inline assembly using registers `r0`-`r3`, `lmg`, `stmg`, `cds`, `ipm`, and memory constraints.

**Integration points:** The test validates atomic compare-and-swap semantics in Valgrind's s390x instruction support and is part of the `INSN_TESTS` suite.

**Risks:** The 32-bit halves of 64-bit fields are intentionally inspected because `cds` operates on doubleword pieces in register pairs; edits can easily invert bit numbering. The local `quad_word` is not explicitly 16-byte aligned because `cds` operates on an 8-byte memory operand, unlike `cdsg`.

**Test/build signals:** Passing output prints before/after states with `cc` matching expected values and no `incorrect` diagnostics. Failures show operand-modification messages or stdout diffs.
