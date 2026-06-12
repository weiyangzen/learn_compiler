# Research: sources/valgrind/none/tests/s390x/add-z14.c

**Purpose:** This small test exercises the z14 `agh` add-halfword style instruction encoding through an explicit `.insn rxy` form, using the shared addition sweep harness.

**Important APIs/data structures:** It includes `add.h` and defines `agh(x, y)` as `.insn rxy,0xe30000000038`. The local `do_regmem_insns()` calls `memsweep(agh, m2, 0)`, and `main()` applies it through `for_each_m2()`.

**Control flow:** `main()` iterates a fixed set of memory operand values via `for_each_m2`. For each value, `do_regmem_insns()` runs the `ADD_REG_MEM`-based sweep over many left-hand operands and prints result and condition code.

**Dependencies:** It depends on the macro machinery in `add.h`, especially `memsweep()` and `for_each_m2()`, and on an s390x assembler accepting the `.insn rxy` encoding.

**Integration points:** The file extends the broader s390x add test family for z14-specific instruction coverage registered in `Makefile.am` as `add-z14`.

**Risks:** Because the instruction is encoded manually, opcode or operand-format mistakes may still compile but test the wrong instruction. The output contract is inherited from `add.h`, so formatting changes in the header affect this test.

**Test/build signals:** Build success requires s390x inline assembly support. Runtime success is deterministic stdout containing add result/condition-code lines for each swept operand pair.
