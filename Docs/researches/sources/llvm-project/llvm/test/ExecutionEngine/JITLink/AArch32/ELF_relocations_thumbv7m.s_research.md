# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_thumbv7m.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch32/ELF_relocations_thumbv7m.s`
Purpose: v7 Thumb relocation suite covering branch, MOVW/MOVT absolute, and MOVW/MOVT PC-relative forms. Important symbols are `jump24_site`, `movw`, `movt`, `movw_prel`, and `movt_prel`, all checked via decoded immediates against synthetic `ext_func/ext_data`. Risk: this is sensitive to Thumb operand indexing and split-immediate encoding.
