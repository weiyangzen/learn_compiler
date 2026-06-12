# Research: sources/valgrind/none/tests/riscv64/testinst.h

**Purpose:** This header is the reusable RISC-V instruction-test harness used by the local RV64 instruction test sources. It wraps individual assembly instructions in controlled register, memory, branch, jump, CSR, floating-point, and atomic execution environments and emits normalized trace output.

**Important APIs/data structures:** Important helpers include `rand_uchar()` for deterministic memory contents and `show_block_diff()` for memory-change reporting. Macro APIs include `ASMINST_2`, `ASMINST_4`, scalar helpers (`TESTINST_0_0`, `TESTINST_1_0`, `TESTINST_1_1`, `TESTINST_1_2`), load/store helpers, LR/SC and AMO helpers, AUIPC/JAL/JALR/branch range and condition helpers, floating-point/FCSR helpers, and CSR helpers. The macros use stack-local `unsigned long w[]` arrays as packed input/output/spill records.

**Control flow:** Including test files call macros directly. Each macro allocates a local workspace, binds the workspace pointer to `t1`, spills tested registers, loads operands, executes the instruction through an `ASMINST_*` wrapper, saves outputs or memory diffs, restores registers/FCSR/CSR state, and prints a stable trace.

**Dependencies:** It includes `tests/malloc.h`, `<stdbool.h>`, and `<stdio.h>`, and uses `memalign16()` and `free()` for memory-test areas. It requires GCC/Clang-style inline assembly, RISC-V register-name constraints, `.option rvc` / `.option norvc`, and instruction strings supplied by callers.

**Integration points:** This header is the integration layer between declarative instruction matrices and Valgrind expected-output tests. It makes tests independent of compiler register allocation for most operands and allows unusual operands such as `sp` by managing registers manually.

**Risks:** The harness reserves `t1`; caller tests using `t1` would corrupt the workspace pointer. Macro complexity makes clobber lists and restore order critical. The output format is part of the testsuite contract, so formatting changes are behavioral changes. Memory tests depend on deterministic pseudo-random initialization and on correct `memalign16()` behavior.

**Test/build signals:** Passing consumers compile with the target RISC-V assembler, run without corrupting registers or memory, and produce stable stdout. Build failures often identify unsupported assembly syntax, bad operand register selection, or missing helper allocation APIs.
