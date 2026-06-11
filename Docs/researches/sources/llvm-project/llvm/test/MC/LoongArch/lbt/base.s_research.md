# Research: sources/llvm-project/llvm/test/MC/LoongArch/lbt/base.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lbt/base.s`
Purpose: broad smoke test for non-vector LBT/base extension instructions such as `addu12i.{w,d}`, `adc/sbc`, `rotr/rotri`, `rcr/rcri`, FP conversion forms, and load/store-left/right style ops `ldl/ldr/stl/str`. Role: protects a heterogeneous collection of extension opcodes and printer aliases in one place. Study note: this file is effectively a mini-catalog for miscellaneous LoongArch extension instructions outside LASX/LSX/LBT-x86/ARM groups.
