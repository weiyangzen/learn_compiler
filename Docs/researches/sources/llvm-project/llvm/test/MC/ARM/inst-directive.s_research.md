# Research: sources/llvm-project/llvm/test/MC/ARM/inst-directive.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/inst-directive.s`
Purpose: checks raw section bytes emitted by `.inst`, `.inst.n`, and `.inst.w` under ARM/Thumb and little-/big-endian targets. Important sections are `.inst.arm_inst`, `.inst.thumb_inst_n`, `.inst.thumb_inst_w`, and `.inst.thumb_inst_inst`; configuration uses `llvm-readobj -S --sd`. Integration role is endian-correct binary layout for instruction directives; study note: `.inst.w` with multiple operands emits concatenated words in source order.
