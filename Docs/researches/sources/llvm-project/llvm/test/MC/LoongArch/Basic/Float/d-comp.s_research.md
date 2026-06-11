# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-comp.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-comp.s`
Comprehensive double-precision FP compare-condition encoding matrix. Important symbols are `fcmp.*.d` across ordered/unordered, signaling/quiet variants, all writing `$fcc0`; it integrates as condition-code opcode coverage. Risk is repetitive but valuable because condition mnemonic tables are easy to miswire.
