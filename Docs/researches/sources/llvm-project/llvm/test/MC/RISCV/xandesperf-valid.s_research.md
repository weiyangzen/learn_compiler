# Research: sources/llvm-project/llvm/test/MC/RISCV/xandesperf-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-valid.s`
Purpose: main positive encoding/disassembly coverage for `+xandesperf` on RV32 and RV64. Important symbols/config: branch/custom compare ops, `bfo*`, `lea.*`, GP-relative add/load/store families, and bit-find/mismatch ops like `nds.ffb`, `ffzmism`, `ffmism`, `flmism`. Dependencies/integration: baseline assembler/disassembler regression for Andes performance ISA; risk/study note: object checks distinguish RV32 vs RV64 branch target printing.
