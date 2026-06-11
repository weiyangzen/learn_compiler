# Research: sources/llvm-project/llvm/test/MC/RISCV/target-abi-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/target-abi-valid.s`
Purpose: validates ELF header flags produced from legal `-target-abi` selections. Important symbols/config: `CHECK-NONE`, `EF_RISCV_FLOAT_ABI_SINGLE`, `EF_RISCV_FLOAT_ABI_DOUBLE`, and `EF_RISCV_RVE` across RV32/RV64 with `+f/+d` and `ilp32e/lp64e`. Dependencies/integration: ties MC target configuration to ELF flag emission via `llvm-readobj`; risk/study note: complements the invalid ABI file by checking observable object metadata.
