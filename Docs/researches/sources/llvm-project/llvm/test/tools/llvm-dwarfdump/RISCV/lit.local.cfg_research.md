# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/RISCV/lit.local.cfg

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/RISCV/lit.local.cfg`
Local lit guard for RISC-V tests. It disables the directory unless `RISCV` appears in `config.root.targets`. Integration and risks mirror the NVPTX config: simple infrastructure glue, but target-name mismatches would suppress coverage.
