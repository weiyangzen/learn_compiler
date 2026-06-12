# Research: sources/valgrind/none/tests/s390x/add_EI.c

**Purpose:** This file tests s390x extended-immediate add instructions, focusing on 32-bit immediate encodings for signed and logical add forms.

**Important APIs/data structures:** It includes `add.h` and `opcodes.h` and uses `ximmsweep()` with `AFI`, `AGFI`, `ALFI`, and `ALGFI` opcode macros. `do_imm_insns()` is the only local test driver.

**Control flow:** `main()` calls `do_imm_insns()`, which sweeps each extended-immediate instruction over representative immediate bit patterns: zero, all ones, signed 16-bit boundary encodings, `0x80000000`, and `0x7fffffff`.

**Dependencies:** It depends on `add.h`'s `ADD_REG_XIMM` and `ximmsweep` mechanics plus opcode-emission macros in `opcodes.h`. s390x inline assembly and manual condition-code extraction are required.

**Integration points:** Registered as `add_EI` in the s390x instruction test list, it complements `add.c` by covering extended-immediate encodings not expressed through ordinary assembler text macros.

**Risks:** The immediate values are split into upper and lower token fragments, so formatting changes can alter the emitted literal. Any bug in `ximmsweep()` affects all tested extended-immediate add variants.

**Test/build signals:** Passing output consists of deterministic add result and condition-code lines. Build failures point to missing `AFI`/`AGFI`/`ALFI`/`ALGFI` macros or assembler support.
