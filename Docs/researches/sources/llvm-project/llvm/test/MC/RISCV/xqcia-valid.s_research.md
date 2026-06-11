# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcia-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcia-valid.s`
Purpose: positive encoding/disassembly coverage for Qualcomm uC arithmetic instructions. Important symbols/config: `qc.shlsat`, `shlusat`, `addsat`, `addusat`, `subsat`, `subusat`, `wrap`, `wrapi`, `norm`, `normu`, `normeu`. Dependencies/integration: baseline MC support test for the extension in both alias and no-alias modes; risk/study note: good opcode sampling, no explicit boundary immediates besides `wrapi 2047`.
