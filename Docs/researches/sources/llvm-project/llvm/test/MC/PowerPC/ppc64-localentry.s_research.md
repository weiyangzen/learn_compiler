# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-localentry.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-localentry.s`
Purpose: tests basic `.localentry` behavior for local functions, branch relocation selection, ABI flag implication, and symbol assignment copying of `Other` bits. Important symbols are `callee1`, `callee2`, `caller`, `caller_other`, `copy1`, and `copy2`; `callee1` gets a localentry offset while `callee2` does not. Integration role: verifies assembler/linker contract that branches to symbols with localentry keep relocations, while plain local symbols may resolve directly within a section. Risk/study note: the `.text.other` case is useful because it forces cross-section relocation behavior, not just same-section resolution.
