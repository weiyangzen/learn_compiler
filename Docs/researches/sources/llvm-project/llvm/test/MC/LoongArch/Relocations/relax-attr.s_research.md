# Research: sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-attr.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Relocations/relax-attr.s`
Purpose: validates that once a relaxable instruction exists, some nearby branches to earlier labels retain relocations under `+relax` while branches to unaffected targets can still be resolved away. Important symbols are `.L0`, `.L1`, `call36 foo`, and relocation kinds `B21`, `B16`, `B26`. Role: guards the “reserve relocations only where relaxation can perturb the target distance” rule. Study note: `.data`’s `.dword .L1` remains a normal absolute relocation in both modes.
