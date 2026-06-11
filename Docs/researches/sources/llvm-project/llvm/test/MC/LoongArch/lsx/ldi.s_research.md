# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/ldi.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ldi.s`
Tests `vldi` plus `vrepli.{b,h,w,d}` canonicalization, with object disassembly expected to print some `vrepli` encodings back as `vldi` immediates. That makes this file important for alias/canonical-disassembly behavior, not just raw encoding.
