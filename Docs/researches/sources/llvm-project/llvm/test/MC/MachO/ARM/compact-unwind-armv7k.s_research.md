# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/compact-unwind-armv7k.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/compact-unwind-armv7k.s`
Purpose: dense regression suite for ARMv7k compact unwind encoding synthesis from CFI. Important symbols are `_test_*` functions covering GPR saves, VFP saves, varargs-like stack setup, and fallback cases that encode as `0x04000000`. Study note: this is a high-value ABI test because compact unwind encoding must match Apple runtime expectations exactly.
