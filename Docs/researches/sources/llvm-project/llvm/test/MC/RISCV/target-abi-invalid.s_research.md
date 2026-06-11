# Research: sources/llvm-project/llvm/test/MC/RISCV/target-abi-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/target-abi-invalid.s`
Purpose: negative coverage for `-target-abi` validation. Important symbols/config: rejects unknown ABIs, 32-bit ABIs on RV64, 64-bit ABIs on RV32, hard-float ABIs without required `F/D`, RV32E/RV64E ABI restrictions, and fatal `ILP32E` with `D` extension cases. Dependencies/integration: exercises front-end target configuration logic rather than instruction parsing; risk/study note: diagnostic text and fatal-error behavior are part of the contract.
