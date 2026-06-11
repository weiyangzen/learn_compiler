# Research: sources/llvm-project/llvm/test/MC/MachO/zerofill-3.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/zerofill-3.s`
Purpose: tests `.lcomm` allocation, alignment, and extern promotion into `__bss`. Important symbols/configuration: `sym_lcomm_C/D` exported, `sym_lcomm_A/B` local, total `__bss` size `0x10`, and a prominent FIXME noting current symbol-order/address-order limitations. Integration role: exercises local-common lowering and symbol sorting; risk is unstable layout or incorrect handling of `.globl` on `.lcomm`.
