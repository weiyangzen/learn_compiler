# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/align-norvc.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/align-norvc.s`
Purpose: checks alignment padding strategy in `.option norvc` code when prior relaxable code may shrink due to RVC. Important configuration is `-mattr=+relax` with and without `-riscv-align-rvc=0`; emitted NOP bytes and `R_RISCV_ALIGN` addends differ accordingly. Integration role: validates worst-case padding calculation independent of current local RVC enablement. Risk/study note: it encodes a policy choice: default padding assumes potential 2-byte shrink opportunities.
