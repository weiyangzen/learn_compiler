# Research: sources/valgrind/none/tests/riscv64/integer.c

**Purpose:** This file is a declarative RV64I integer instruction exerciser for Valgrind's `none` tool tests. It covers the base RV64I shared operations plus RV64-only word-sized additions, emitting deterministic textual traces for instruction results, memory effects, branch decisions, and jump targets.

**Important APIs/data structures:** The file depends almost entirely on `testinst.h` macros such as `TESTINST_1_0`, `TESTINST_1_2`, `TESTINST_1_1_LOAD`, `TESTINST_0_2_STORE`, `TESTINST_1_0_AUIPC`, `TESTINST_1_0_JAL_RANGE`, `TESTINST_1_1_JALR_RANGE`, and branch-condition helpers. There are no local structs; the main local APIs are `test_integer_shared()` and `test_integer_additions()`.

**Control flow:** `main()` calls `test_integer_shared()` followed by `test_integer_additions()`. Each function prints a heading and then invokes macro-expanded inline assembly cases for instruction families: upper-immediate, jumps, conditional branches, loads/stores, immediate ALU operations, register-register ALU operations, shifts, and RV64 word variants.

**Dependencies:** It includes `testinst.h`, which provides the inline assembly harness, random byte generation, memory-diff display, register spilling, compressed/non-compressed instruction selection, and output formatting. It also relies on a RISC-V compiler/assembler that accepts the named RV64I instructions and register names.

**Integration points:** The output is intended to match Valgrind test expected-output files driven by the surrounding testsuite. The file validates Valgrind's RISC-V instruction decoder/lifter by comparing the observed guest execution behavior under `none` with fixed native-style traces.

**Risks:** The test is macro-generated, so a harness bug can affect many instruction cases. Register `t1` is reserved by the harness and must not be used as a tested operand. Jump-range tests cover only selected immediate ranges, and comments note partial coverage for some branch/jump immediates. Host assembler support and RV64 execution availability are hard prerequisites.

**Test/build signals:** Successful build requires RV64 target compilation. Successful execution exits `0` after producing stable traces. Failures are usually compile-time assembler errors, unexpected Valgrind decode/lift behavior visible in stdout diffs, or runtime faults from incorrect load/store/jump emulation.
