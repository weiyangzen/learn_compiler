# Research: sources/valgrind/none/tests/s390x/add.c

**Purpose:** This file is the main s390x addition instruction exerciser. It covers signed and logical add variants across register-memory, register-register, immediate, carry-in, and long-displacement forms.

**Important APIs/data structures:** It includes `add.h` and `opcodes.h`, defines textual instruction macros such as `ahi`, `aghi`, `a`, `ah`, `ag`, `al`, `alg`, `ar`, `agr`, `alr`, `algr`, `alc`, and `alcg`, and uses sweep macros `immsweep`, `memsweep`, `regsweep`, `ldispsweep`, and `for_each_m2`.

**Control flow:** `main()` runs `for_each_m2(do_regmem_insns)` to sweep memory/register operands, then calls `do_imm_insns()` for short immediate values. `do_regmem_insns()` invokes each instruction family with normal and carry-in configurations and prints results with condition codes.

**Dependencies:** It depends on `add.h` for execution/output macros and on `opcodes.h` for long-displacement opcode macros such as `AHY`, `AY`, and `ALY`. It requires s390x inline assembly and condition-code extraction via `ipm`.

**Integration points:** This is a core s390x `none` instruction test registered through `Makefile.am` and expected-output artifacts. It shares `add.h` with `add_EI.c`, `add_GE.c`, and `add-z14.c`.

**Risks:** The file has a duplicate `agf` macro definition, which is harmless but can obscure edits. Carry setup relies on register 0 side effects before the tested instruction. Macro-generated inline assembly is sensitive to GCC register allocation and the workarounds in `add.h`.

**Test/build signals:** A passing run emits deterministic arithmetic and condition-code traces for all operand sweeps. Build failures usually indicate unsupported s390x mnemonics/opcode macros or inline-assembly constraints.
