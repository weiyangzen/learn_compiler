# Research: sources/llvm-project/llvm/test/MC/VE/VFMF.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VFMF.s`
Very broad test for `vfmk.d` and packed `vfmk.s.{up,lo}` condition-mask generation with conditions `at/af/gt/lt/ne/eq/ge/le/num/nan/...`. Dependencies are condition-code alias tables, vector/mask operand parsing, and optional source vector/mask operands; role is a major coverage point for VE FP mask-generation syntax. Study note: this is one of the richest alias files in the VE suite and a good map of FP condition naming.
