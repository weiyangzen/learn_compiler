# Research: sources/valgrind/none/tests/riscv64/muldiv.c

**Purpose:** This file tests the RV64M multiplication/division extension by running representative register-register multiply, divide, and remainder instructions and printing their observed outputs. It covers both full 64-bit operations and RV64 word-sized additions.

**Important APIs/data structures:** It uses `TESTINST_1_2` from `testinst.h` for all instruction executions. Local APIs are `test_muldiv_shared()` for `mul`, `mulh`, `mulhu`, `div`, `divu`, `rem`, and `remu`, and `test_muldiv_additions()` for `mulw`, `divw`, `divuw`, `remw`, and `remuw`.

**Control flow:** `main()` calls the shared test block, then the RV64 addition block. Each block prints a heading and iterates manually written macro invocations over edge-case operands: zero, all ones, signed min/max boundaries, 32-bit boundaries for word operations, and destination-register corner cases including `zero`.

**Dependencies:** The file includes `testinst.h` for inline assembly setup and formatted output. It depends on a RISC-V assembler supporting the M extension instruction mnemonics and on the harness's reservation of `t1` as the scratch pointer register.

**Integration points:** It is part of the Valgrind `none` tests for RISC-V instruction semantics. The stdout records are intended for expected-output comparison and exercise Valgrind's handling of signedness, divide-by-zero architectural behavior, overflow, high-half multiplication, and word-result sign extension.

**Risks:** `mulhsu` is explicitly marked "Not currently handled", so signed-by-unsigned high-half multiplication is a coverage gap. The macro harness observes outputs rather than computing expected values inline; regressions are detected through golden stdout diffs. Division edge cases can expose differences between host execution, assembler behavior, and Valgrind lifting.

**Test/build signals:** A passing run builds for RV64 with the M extension and exits `0`. Useful signals are exact stdout stability, no assembler rejection of M-extension mnemonics, and no Valgrind illegal-instruction or semantic mismatches in expected-output comparisons.
