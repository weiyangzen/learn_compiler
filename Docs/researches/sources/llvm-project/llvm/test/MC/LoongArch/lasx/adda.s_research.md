# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/adda.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/adda.s`
Purpose: positive test for LASX `xvadda.{b,h,w,d}` absolute-add forms. It checks only assembly/disassembly identity and encoding bytes. Role: regression for a narrow opcode family neighboring `xvadd`. Risk/study note: no unsigned or immediate forms appear here, so companion files provide broader family coverage.
