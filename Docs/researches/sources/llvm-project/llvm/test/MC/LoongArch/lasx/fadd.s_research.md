# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/fadd.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/fadd.s`
Purpose: encode/decode regression for LASX floating add `xvfadd.{s,d}`. Role: protects fp vector arithmetic opcode mapping. Risk/study note: only `s` and `d` widths exist here, matching floating lane types.
