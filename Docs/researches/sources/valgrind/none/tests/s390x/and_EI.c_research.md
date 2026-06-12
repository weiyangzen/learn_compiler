# Research: sources/valgrind/none/tests/s390x/and_EI.c

**Purpose:** This file tests s390x extended-immediate logical AND instruction forms, currently focused on `NIHF` patterns.

**Important APIs/data structures:** It includes `and.h` and `opcodes.h`. `do_imm_insns()` calls `immsweep(NIHF, ...)` over a representative set of 32-bit masks: zero, byte masks, alternating `55`/`aa` patterns, halfword masks, and all ones.

**Control flow:** `main()` calls `do_imm_insns()` and returns. Each sweep tests the immediate mask against many left-hand operand bit patterns and prints the resulting value and condition code.

**Dependencies:** It depends on `and.h`'s `AND_REG_IMM`/`immsweep` and the `NIHF` opcode macro from `opcodes.h`. It requires s390x inline assembly and condition-code extraction.

**Integration points:** Registered as `and_EI`, it complements `and.c` by covering extended-immediate encoding that is not represented by the ordinary `ni`/`nihh`/`nill` cases.

**Risks:** Coverage is limited to `NIHF`; other extended-immediate logical forms are not present here. Macro-generated instruction encoding can fail late as expected-output differences rather than obvious compile errors.

**Test/build signals:** A passing run emits deterministic `NIHF` AND traces for each mask and operand sweep. Build failures point to missing `NIHF` support or harness macro issues.
