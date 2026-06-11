# Research: sources/llvm-project/llvm/unittests/tools/llvm-exegesis/RISCV/TestBase.h

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-exegesis/RISCV/TestBase.h`
- Defines `RISCVTestBase` with triple `"riscv64-unknown-linux"` and CPU `"generic-rv64"`, plus one-time RISCV target registration.
- Important symbol is shared `LLVMState State`.
- Integration role: common fixture ensuring uniform backend state for RISCV tests.
