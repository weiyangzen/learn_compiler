# Research: sources/valgrind/none/tests/s390x/add_GE.c

**Purpose:** This file tests s390x memory-immediate add instructions for signed and logical forms with 8-bit immediate values.

**Important APIs/data structures:** It includes `add.h` and `opcodes.h`, and `do_memimm_insns()` calls `memimmsweep()` for `ASI`, `AGSI`, `ALSI`, and `ALGSI` with immediate bytes `00`, `01`, `ff`, `80`, and `7f`.

**Control flow:** `main()` calls `do_memimm_insns()`. Each macro expansion updates a memory operand, extracts the condition code, and prints the before/immediate/result tuple.

**Dependencies:** The file depends on `add.h`'s `ADD_MEM_IMM` and `memimmsweep`, and on opcode macros in `opcodes.h`. It requires s390x support for the memory-immediate add encodings.

**Integration points:** It is the `add_GE` companion to the broader add tests, targeting memory-immediate instructions that are not covered by register/register or register/memory sweeps.

**Risks:** The macros sign-extend or interpret immediate bytes in the harness output, so errors can look like semantic failures. Manual opcode macros hide assembler syntax validation.

**Test/build signals:** A successful run exits `0` and emits expected add-memory-immediate traces. Build problems usually mean missing opcode macros or unsupported s390x instruction formats.
