# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/prfb.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfb.s`
Purpose: positive coverage for general `prfb` under `+sve/+sme`: all 16 prefetch-hint encodings and VL-scaled scalar addressing bounds. Integration role: it anchors mnemonic/immediate-name mapping (`pldl1keep` etc.) plus canonical disassembly for raw numeric hints.
