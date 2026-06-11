# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loclists_nouse.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loclists_nouse.s`
- Purpose/role: regression test that the presence of an unused `.debug_loclists` section does not disturb ordinary `.debug_info` dumping.
- Key points: the CU has no loclists references, and the section contains only one byte. The integration point is “ignore unused auxiliary section unless requested.”
