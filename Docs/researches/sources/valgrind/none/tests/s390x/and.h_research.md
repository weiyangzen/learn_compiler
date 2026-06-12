# Research: sources/valgrind/none/tests/s390x/and.h

**Purpose:** This header provides the shared execution and sweep macros for s390x logical AND instruction tests.

**Important APIs/data structures:** Key macros are `AND_REG_MEM`, `AND_REG_REG`, `AND_REG_IMM`, `AND_MEM_IMM`, `AND_NY`, `AND_NIY`, plus sweeps `memsweep`, `regsweep`, `immsweep`, `memimmsweep`, `nysweep`, and `niysweep`. It declares `volatile long v` as a compiler-codegen workaround.

**Control flow:** Consumer files define or pass instruction mnemonics/opcode macros. Each execution macro loads an operand, executes the AND instruction, extracts condition code with `ipm`/`srl`, stores workaround results where needed, and prints operands, result, and condition code.

**Dependencies:** It includes `<stdio.h>` and expects an s390x compiler with GNU inline assembly. Some macros require opcode emitters such as `NY` and `NIY` from `opcodes.h`.

**Integration points:** It is used by `and.c` and `and_EI.c`, giving both files consistent operand sweeps and output format.

**Risks:** Fixed-register bindings in immediate and `NY`/`NIY` paths are sensitive to compiler constraints. Token-pasted immediates and manual opcode macros are fragile. Since the header prints directly, output-format edits affect every AND expected-output file.

**Test/build signals:** Valid consumers compile on s390x and emit stable AND traces. Build failures commonly indicate missing opcode macros, unsupported constraints, or assembler rejection of generated instruction text.
