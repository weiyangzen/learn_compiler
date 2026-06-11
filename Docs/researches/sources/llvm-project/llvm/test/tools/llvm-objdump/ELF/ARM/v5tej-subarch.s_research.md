# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v5tej-subarch.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v5tej-subarch.s`
Purpose: checks ARMv5TEJ support for `bxj`. It is a minimal feature-gating test keyed by symbol `bxj` and the expected encoding. Integration role is decoder enablement for Jazelle-era instructions; risk is low and isolated.
