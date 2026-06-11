# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/avgr.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/avgr.s`
Purpose: same style coverage for rounding-average LASX instructions `xvavgr.*` and `xvavgr.*u`. Dependencies are standard MC/objdump/FileCheck encode-decode checks. Role: regression for a sibling opcode family of `xvavg`. Study note: rounding behavior is not executed here; only the assembler surface is validated.
