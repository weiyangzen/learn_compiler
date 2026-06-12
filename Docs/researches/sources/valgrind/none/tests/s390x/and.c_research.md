# Research: sources/valgrind/none/tests/s390x/and.c

**Purpose:** This file tests s390x logical AND instructions across register-memory, register-register, memory-immediate, register-immediate, and long-displacement-style forms.

**Important APIs/data structures:** It includes `and.h` and `opcodes.h`, defines instruction encoders for `nihh`, `nihl`, `nilh`, and `nill` via `.long`, and uses `memimmsweep`, `niysweep`, `immsweep`, `memsweep`, `regsweep`, and `nysweep`.

**Control flow:** `main()` calls `do_regmem_insns()` for a fixed set of bit-pattern operands, then calls `do_imm_insns()`. Register/memory tests exercise `n`, `ng`, `nr`, `ngr`, and `ny`; immediate tests exercise `ni`, `niy`, and high/low halfword immediate forms.

**Dependencies:** It depends on the shared AND harness in `and.h`, opcode macros in `opcodes.h` for `NY` and `NIY`, and s390x inline assembly. Immediate halfword forms are encoded manually with `.long`.

**Integration points:** This is the primary `and` instruction test in the s390x `none` suite and supplies coverage complementary to `and_EI.c`.

**Risks:** Manual `.long` encodings can silently test a wrong opcode if token fragments are changed incorrectly. The source repeats some operand values, which is harmless but may give a false sense of unique coverage. Output formatting is inherited from the shared header.

**Test/build signals:** Passing execution prints deterministic bitwise-AND results and condition codes. Failures show as assembler errors, illegal instructions, or expected-output diffs.
